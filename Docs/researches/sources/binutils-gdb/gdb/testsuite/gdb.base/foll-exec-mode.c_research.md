# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/foll-exec-mode.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/foll-exec-mode.c`
Purpose: exec-following test that rewrites its own path from `foll-exec-mode` to `execd-prog` before `execlp`. Key symbols/config: global `global_i`, locals `local_j/local_k`, `prog[PATH_MAX]`, fixed-offset `memcpy` name rewrite, breakpoint on `execlp`. Dependencies/integration: relies on naming convention and coexistence with `execd-prog`. Risks/study notes: path rewrite is string-length fragile but sufficient for controlled test naming.
