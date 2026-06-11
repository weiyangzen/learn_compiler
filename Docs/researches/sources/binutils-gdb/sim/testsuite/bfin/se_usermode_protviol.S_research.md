# Research: sources/binutils-gdb/sim/testsuite/bfin/se_usermode_protviol.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_usermode_protviol.S`
User-mode protection-violation test that drops into user mode via `RTI`, executes supervisor-only operations, and expects `R5 == 36` after `XHANDLE` counts `EXCAUSE 0x2E` faults. Important symbols are `STARTUSER`, `BEGIN`, `XHANDLE`, and the runtime-selected expected cause in `R6`; it depends on the same Blackfin test harness, and the main study point is that some instructions are expected to fault on write/read/stack/return access while one later case switches `R6 = 0x22`, revealing mixed exception-class coverage inside one script.
