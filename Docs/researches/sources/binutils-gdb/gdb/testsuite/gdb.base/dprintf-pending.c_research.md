# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-pending.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-pending.c`
Purpose: pending `dprintf` on symbols from a shared object. Key symbols/config: global `k`, external `pendfunc(int)`, three calls with different state. Dependencies/integration: linked with `dprintf-pendshr.c`; first call is the initial breakpoint site. Risks/study notes: debugger must handle symbol resolution possibly before the callee is loaded/known.
