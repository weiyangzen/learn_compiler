# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm.S`
Purpose: base test for Blackfin loop setup pipelining on both loop engines without nested replacement tricks. It validates that a range of `LSETUP` forms execute in an interrupt handler and return cleanly.

Important symbols/configuration: `IGV15_ISR` programs `P0=5` and runs `l0`..`l6` using `LC0`/`LC1`, then `m0`..`m6` using `LC1`. Each successive loop body adds more arithmetic before the loop-closing store, ending with the longest bodies that mutate `R5`, `R6`, `R7`, and `R4`. Reset raises IVG15, then `USER_CODE` is just a pass stub.

Dependencies: same `std.inc`/`selfcheck.inc`/`symtable.inc`/`mmrs.inc` harness and EVT setup macros as neighboring tests. Uses push-to-stack instructions as observable loop-closing work.

Integration role: baseline sequencer test covering progressively larger loop bodies and both hardware loop counters. It serves as the reference case for later variants that add hazards or overwrite scenarios.

Risks: again, no explicit postconditions beyond “did not break execution.” Because stacks are tiny (`STACKSIZE=0x10`) yet the ISR repeatedly pushes register groups, the test is intentionally stressing semantics more than safe stack accounting.

Study notes: `l6` switches from `LC0` to `LC1`, so the file also checks that the second loop engine works with the same body shape used earlier for the first.
