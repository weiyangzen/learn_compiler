# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-1.s`
Purpose: simplest positive SCFI testcase for stack-pointer increment via `addq`. Symbols/config: `foo`; `.cfi_startproc`, `addq $8,%rsp`, `.cfi_def_cfa_offset 0`, `ret`. Dependencies/integration: SCFI should reconcile explicit CFI with direct SP adjustment. Risks/study: tiny baseline.
