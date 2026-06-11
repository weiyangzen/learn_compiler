# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-pendshr.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-pendshr.c`
Purpose: defines the pending shared-library target functions. Key symbols/config: `pendfunc1(int)` local calc, `pendfunc(int)` wrapper. Dependencies/integration: called from `dprintf-pending.c`. Risks/study notes: wrapper layering gives multiple symbol targets.
