# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_lr.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_lr.S`
Purpose: test writes to loop registers `LT0/LB0` while loops are active, for both LC0-backed and LC1-backed loops. `IGV15_ISR` repeatedly places `LT0` or `LB0` assignments at different positions relative to loop setup and body execution, often paired with stack stores to keep execution busy; later blocks repeat the same shapes under `LC1`. Dependencies are the supervisor scaffold and `LD32_LABEL`; study risk is that the test mutates only loop register 0 even while using `LC1`, so it is specifically probing cross-bank interaction rather than symmetric loop-register updates.
