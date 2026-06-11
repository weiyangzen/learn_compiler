# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_int.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_ppm_int.S`
Purpose: interrupt-context test for loop setup plus `CSYNC`, specifically checking whether loop state survives synchronization points and still terminates correctly. Unlike the IVG15-based files above, the main loop bodies execute in `USER_CODE`.

Important symbols/configuration: reset installs handlers, enables interrupts, performs `CSYNC`, sets `RETI=USER_CODE`, and enters directly. `USER_CODE` programs short `LC0` and `LC1` loops (`l0`, `l3`, `m0`, `m3`) with `CSYNC` placed between setup and loop completion, then finishes with `dbg_pass`. `IGV15_ISR` is inert here.

Dependencies: same test harness includes plus MMR symbols. Success depends on correct `CSYNC` semantics and correct loop register state across synchronization.

Integration role: tests the interaction between sequencer loop machinery and pipeline synchronization rather than interrupt dispatch. It complements the ISR-based loop tests by moving the hazard into normal execution.

Risks: only four loop shapes are covered, and no explicit register checks verify trip counts. Mis-implemented `CSYNC` that does not fully serialize loop setup may surface only as hangs or skipped pass/fail flow.

Study notes: this is the cleanest file here for studying “loop setup + barrier” behavior because the body is short and the relevant hazard points are obvious.
