# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-2.s`
Purpose: backward-flow SCFI testcase requiring synthesized `.cfi_remember_state/.cfi_restore_state`. Symbols/config: `foo`; duplicated epilogues under different branch outcomes. Dependencies/integration: SCFI pass must infer equivalent CFI states across control-flow joins/splits. Risks/study: comments explain the optimization/correctness goal.
