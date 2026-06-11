# Research: sources/binutils-gdb/sim/testsuite/bfin/c_except_sys_sstep.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_sys_sstep.S`
- Purpose: tests supervisor single-step exception handling.
- Key items: full event table setup, `SYSCFG = 1` enables single-step, handler inspects `SEQSTAT` EXCAUSE `0x10`, increments `R4`, and disables stepping on `EXCPT 3`.
- Integration/risk/study: the check `R4 == 0x0b` bakes in a specific executed-instruction count, so this is sensitive to precise simulator pipeline/event timing.
