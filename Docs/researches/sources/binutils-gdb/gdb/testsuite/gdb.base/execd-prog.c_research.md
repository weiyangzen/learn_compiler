# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/execd-prog.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/execd-prog.c`
Purpose: program executed via `exec*` by other tests to verify symbol/context replacement after exec. Key symbols/config: global `global_i` deliberately conflicts with caller program, local `local_j`, output of received argument. Dependencies/integration: run from `foll-exec*` tests. Risks/study notes: comments explicitly define which pre-exec symbols must become inaccessible after `exec`.
