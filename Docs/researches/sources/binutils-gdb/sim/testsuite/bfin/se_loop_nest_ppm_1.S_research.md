# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_1.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_1.S`
Purpose: Blackfin simulator sequencer test for nested `LSETUP` behavior when both loop counters are programmed back-to-back inside `IGV15_ISR`. The reset path is the standard operating-environment harness: zero registers, install EVTs, enable all interrupts, `RAISE 15`, then return to `USER_CODE`.

Important symbols/configuration: `IGV15_ISR` is the real test body. It sets `P0=5`, `P1=4`, then emits seven loop forms, repeatedly programming `LC0` and `LC1` with identical `(start,end)` pairs and varying loop body length and pushed register ranges (`(R7:5)` then `(R7:4)`). `USER_CODE` only executes `dbg_pass`, so success means the ISR sequence completed without trapping or hanging.

Dependencies: heavy macro use from `test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `symtable.inc`, and `mmrs.inc`; uses EVT/IMASK MMR symbols and stack labels emitted by the harness. Data sections only provide minimal memory anchors and stacks.

Integration role: this is a pure simulator/CPU-model conformance test for nested hardware loop setup semantics under interrupt dispatch. It exercises loop register programming rather than algorithmic results.

Risks: there are no `CHECKREG` assertions on final register or stack contents, so regressions may only surface as control-flow failures, exceptions, or deadlock. The double `LSETUP` pattern also depends on exact Blackfin write/overwrite timing for `LC0`/`LC1`.

Study notes: compare with `se_loop_nest_ppm_2.S`; this file uses the same loop start/end for both loop registers, making it the simpler nested-loop overwrite case.
