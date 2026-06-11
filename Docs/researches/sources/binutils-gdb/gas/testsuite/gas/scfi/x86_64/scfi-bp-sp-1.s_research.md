# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-1.s`
Purpose: positive SCFI testcase for switching CFA tracking from `%rsp` to `%rbp` and back. Symbols/config: `foo`; standard frame setup, manual `mov %rbp,%rsp`, `pop %rbp`, `ret`. Dependencies/integration: CFA-register transition logic. Risks/study: clean baseline.
