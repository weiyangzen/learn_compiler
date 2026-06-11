# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-1.s`
Purpose: positive SCFI CFG testcase with one dominator block and two exits. Symbols/config: `main`; saves `%rbx`, calls `fopen/ferror/fclose`, uses `.cfi_remember_state/.cfi_restore_state` across the early-return path. Dependencies/integration: CFG plus CFI-state branching/merging. Risks/study: realistic control-flow example.
