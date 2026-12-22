# Migrar de Mercurial para Git (`hgtogit`)
 
> [English](README.md)
 
Um script Python 3 independente para migrar repositórios Mercurial (`hg`) para Git, criado para repositórios com subrepositórios (`.hgsub` / `.hgsubstate`), históricos de merge complexos e grandes quantidades de commits.
 
- [Migrar de Mercurial para Git (`hgtogit`)](#migrar-de-mercurial-para-git-hgtogit)
  - [Por que `hgtogit`?](#por-que-hgtogit)
  - [Pré-requisitos e estrutura de diretórios](#pré-requisitos-e-estrutura-de-diretórios)
  - [Configuração](#configuração)
  - [Migrar um repositório Hg existente para um Git local](#migrar-um-repositório-hg-existente-para-um-git-local)
  - [Retomar uma migração interrompida](#retomar-uma-migração-interrompida)
  - [Verificar com a suíte de testes sintéticos](#verificar-com-a-suíte-de-testes-sintéticos)
  - [Como funciona](#como-funciona)
  - [Branches, bookmarks e limitações](#branches-bookmarks-e-limitações)
 
---
 
## Por que `hgtogit`?
 
Ferramentas como `hg-fast-export` e `hg-git` costumam ter dificuldade com subrepositórios, migrações longas no Windows ou execuções interrompidas. O `hgtogit` cobre essas lacunas:
 
- **Mapeamento dinâmico de submódulos**: Traduz os hashes Mercurial de 40 caracteres do `.hgsubstate` em hashes de commit do Git usando `hg2git-mapping` / `hg2git-marks`, fixando o `.gitmodules` e os gitlinks em cada commit.
- **Save-points por commit e retomada**: Salva o progresso (`hg_to_git_save.json` e `last_substates_save.json`) a cada commit, para você pausar ou se recuperar sem recomeçar do commit `0`.
- **Merges reais com 2 pais**: Faz checkout do `p1node` e grava o `p2node` em `.git/MERGE_HEAD` antes de commitar, preservando a topologia original do grafo.
- **Nenhuma head órfã**: Toda head do Mercurial (branches abertas, fechadas ou não mescladas, heads extras em `default`) e todo bookmark ganha uma branch própria do Git em `hg/`, então nenhum commit fica inalcançável (veja [Branches, bookmarks e limitações](#branches-bookmarks-e-limitações)).
- **Proteção dos diretórios de submódulos**: Exclui as pastas dos submódulos ativos durante o `rsync`, para que os metadados `.git` aninhados nunca sejam sobrescritos.
- **Pronto para Windows e sem dependências Python**: Usa apenas a biblioteca padrão do Python 3 e as ferramentas de linha de comando `git`, `hg` e `rsync`, com limpeza de objetos somente leitura no NTFS e mensagens de commit em UTF-8 gravadas via arquivo.
 
---
 
## Pré-requisitos e estrutura de diretórios
 
Garanta que as seguintes ferramentas estejam disponíveis no `PATH`:
 
- `python` (Python 3.8+; a suíte de testes foi executada no 3.13)
- `git`
- `hg` (Mercurial)
- `rsync` (no Windows, disponível via Git Bash / MSYS2 / WSL)
 
### Estrutura esperada antes de executar
 
1. **Repositório Hg de origem (`REPO_HG`)**: Um clone/cópia local do seu repositório Mercurial.
2. **Repositórios Git dos submódulos já convertidos (`SUBREPOS`)**: Cada subrepositório listado no `.hgsubstate` precisa já estar convertido para um repositório Git local (por exemplo, via `hg-fast-export`) contendo `.git/hg2git-mapping` e `.git/hg2git-marks`.
3. **Diretório de trabalho**: Execute o `hgtogit.py` a partir do **mesmo diretório** onde o script está (ou onde você quer que `migration_report.txt`, `hg_to_git_save.json` e `last_substates_save.json` sejam gravados).
 
> **Aviso:** Com `START_COMMIT_IDX = 0`, o script apaga e recria o `REPO_GIT` do zero. Nunca aponte o `REPO_GIT` para um diretório com trabalho não salvo.
 
---
 
## Configuração
 
Edite as constantes no topo do `hgtogit.py`:
 
```python
REPO_HG = "/path/to/source/mercurial/repo"
REPO_GIT = "/path/to/destination/git/repo"
 
SUBREPOS = {
    "subrepo_1": {
        "git_path": "/path/to/subrepo_1.git",
        "git_repo_url": "/path/to/subrepo_1.git/",
        "mapping_file": "/path/to/subrepo_1.git/.git/hg2git-mapping",
        "marks_file": "/path/to/subrepo_1.git/.git/hg2git-marks",
    },
}
 
START_COMMIT_IDX = 0
END_COMMIT_IDX = None  # None = processa até o último commit
```
 
---
 
## Migrar um repositório Hg existente para um Git local
 
Vá para o diretório que contém o `hgtogit.py`:
 
```sh
cd /path/to/hgtogit
python hgtogit.py
```
 
O script vai inicializar o `REPO_GIT`, reproduzir cada revisão do Mercurial em ordem cronológica, mapear os submódulos, criar a `main` mais uma branch `hg/...` para cada outra head e cada bookmark, e executar `git submodule update --init --recursive`.
 
Para inspecionar o histórico Git resultante:
 
```sh
cd /path/to/destination/git/repo
git log --all --decorate --oneline --graph
```
 
---
 
## Retomar uma migração interrompida
 
Se a migração parar no meio (veja o `migration_report.txt` ou a saída do console para saber o último índice concluído):
 
1. Mantenha `hg_to_git_save.json` e `last_substates_save.json` no diretório de trabalho.
2. Atualize `START_COMMIT_IDX` no `hgtogit.py` para o índice do próximo commit a processar (por exemplo, `START_COMMIT_IDX = 1500`).
3. Execute `python hgtogit.py` novamente, a partir do **mesmo diretório** onde estão os arquivos JSON de save-point.
 
---
 
## Verificar com a suíte de testes sintéticos
 
Você pode verificar a lógica da migração offline, sem nenhum repositório privado, com a suíte de testes sintéticos incluída:
 
```sh
python -m py_compile hgtogit.py
python -m unittest -v test_synthetic_hgtogit.py
```
 
O `test_refs_hgtogit.py` monta repositórios Mercurial reais (branches mescladas, abertas e fechadas, bookmarks, várias heads em `default`, nomes de branch estranhos, um subrepositório) e confere o resultado da migração. Ele precisa de `hg`, `git` e `rsync` no `PATH` e também executa o `hgtogit_orig.py`, a versão anterior a esta correção, para demonstrar o problema e conferir que o resultado não muda onde nada se perdia.
 
Você pode rodar as mesmas verificações na sua própria migração:
 
```sh
# commits no Mercurial x commits no Git (os dois números devem ser iguais)
hg log -T "x\n" | wc -l                              # dentro do repositório Hg
git rev-list --all | wc -l                           # dentro do REPO_GIT
 
# nenhum commit pode ficar sem uma branch apontando para ele
git fsck --unreachable --no-reflogs | grep "unreachable commit"   # não deve imprimir nada
```
 
---
 
## Como funciona
 
Para cada revisão de `START_COMMIT_IDX` até `END_COMMIT_IDX`, o `hgtogit.py` executa:
 
1. **Checkout do pai**: Faz checkout do `p1node` no Git e grava o `p2node` (se existir) em `.git/MERGE_HEAD`.
2. **Atualização do Mercurial**: Limpa as pastas físicas dos subrepositórios em `REPO_HG` e executa `hg update -C <rev>`.
3. **Sincronização de arquivos**: Lê o `.hgsubstate` e executa o `rsync` de `REPO_HG` para `REPO_GIT`, excluindo `.hg/`, `.git/` e os submódulos ativos.
4. **Atualização dos submódulos**: Resolve o hash de cada subrepositório Hg para o hash Git via `hg2git-mapping` / `hg2git-marks` e atualiza o `.gitmodules` e os ponteiros de gitlink.
5. **Commit e checkpoint**: Faz o commit com o autor, email, data (com segundos) e mensagem UTF-8 originais, e depois grava `HG_TO_GIT` e `last_substates` em disco.
 
Depois da última revisão:
 
6. **`main`**: Aponta a `main` para o commit mais recente da branch `default` do Mercurial. Se não houver branch `default`, a `main` aponta para o último commit processado.
7. **Heads**: Encontra todo commit sem filho (uma head) e cria `hg/branch/<nome da branch>` para cada um, exceto o commit para onde a `main` aponta. Se o nome já estiver em uso (duas heads na mesma branch, ou nomes que diferem só por maiúsculas e minúsculas), o número da revisão é acrescentado (`hg/branch/foo-12`).
8. **Bookmarks**: Cria `hg/bookmark/<nome>` para cada bookmark do Mercurial.
 
Nomes que o Git rejeita são ajustados (espaços, `~ ^ : ? * [ \`, `..`, `@{`, terminação `.lock`). Se não sobrar nada aproveitável, a ref se chama `rev-<número>`. Repetir a etapa final remove antes as branches `hg/*` antigas, então é seguro repeti-la.
 
---
 
## Branches, bookmarks e limitações
 
O que você recebe no Git:
 
| No Mercurial | No Git |
|---|---|
| Commit mais recente de `default` | `main` |
| Qualquer outra head (aberta, fechada ou nunca mesclada), inclusive uma head extra em `default` | `hg/branch/<nome>` |
| Bookmark | `hg/bookmark/<nome>` |
 
Limitações conhecidas:
 
- **Os nomes de branch só são registrados nas heads.** Um commit no meio de uma branch nomeada fica alcançável, mas o Git não guarda a qual branch do Mercurial ele pertencia.
- **As tags do Mercurial não são convertidas em tags do Git.** O arquivo `.hgtags` é copiado como qualquer outro arquivo.
- **Os subrepositórios não são tratados aqui.** Cada um precisa já estar convertido para Git (veja os [Pré-requisitos](#pré-requisitos-e-estrutura-de-diretórios)); este script não cria refs dentro deles.
- **As datas mantêm os segundos.** Versões antigas usavam o `isodate` do Mercurial, que descartava os segundos. Por isso, uma migração feita com uma versão antiga tem hashes de commit diferentes de uma feita com esta versão. Defina `HG_DATE_FORMAT = "isodate"` para reproduzir os hashes antigos.
- **Retomar** uma migração iniciada com uma versão antiga mistura os dois formatos de data, a menos que você defina `HG_DATE_FORMAT = "isodate"`.
- As execuções com `END_COMMIT_IDX` consideram apenas os commits que processaram ao escolher a `main` e as heads.
- Só os casos cobertos pelo `test_refs_hgtogit.py` foram testados. Um repositório com um layout que não esteja nessa lista pode se comportar de outra forma, então rode as verificações acima no seu próprio resultado.
 
