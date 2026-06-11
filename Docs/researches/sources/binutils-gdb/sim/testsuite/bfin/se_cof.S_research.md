# Research: sources/binutils-gdb/sim/testsuite/bfin/se_cof.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_cof.S`
Purpose: stress a control-flow sequence involving an MMR read stall followed by short branches inside `IGV15_ISR`. The ISR reads `DMEM_CONTROL` through `P0`, comments that the MMR load stalls, then executes `JUMP.S lab1`, a mispredicted `IF !CC JUMP 2`, and a second `JUMP.S lab2` before `RTI`; the reset path only needs basic EVT/IMASK setup and then raises IVG15. Dependencies are `std.inc`, `selfcheck.inc`, `symtable.inc`, `mmrs.inc`; study risk is again low observability, because success is defined by not wedging the simulator and eventually reaching `USER_CODE`.
