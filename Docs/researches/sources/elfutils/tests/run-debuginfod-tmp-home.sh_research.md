# Research: sources/elfutils/tests/run-debuginfod-tmp-home.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-tmp-home.sh`
- Purpose/integration: exercises debuginfod client cache path precedence. After indexing a generated executable with unusual filename characters, it checks default `$HOME/.cache/debuginfod_client`, `XDG_CACHE_HOME`, legacy `$HOME/.debuginfod_client_cache`, and explicit `DEBUGINFOD_CACHE_PATH` priority ordering.
- Risks/study notes: depends on exact cache layout conventions and on unavailable `debuginfod-subr.sh` helpers. The legacy-cache copy uses `|| true`, so stale negative-hit artifacts or tool noise are tolerated rather than diagnosed.
