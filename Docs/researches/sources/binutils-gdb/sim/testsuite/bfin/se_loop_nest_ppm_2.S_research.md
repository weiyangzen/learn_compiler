# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_2.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_nest_ppm_2.S`
Purpose: variant of the nested hardware-loop test that stresses partial-overlap and degenerate-loop endpoints for both `LC0` and `LC1`. The boot/EVT scaffold matches the other operating-environment BFIN tests.

Important symbols/configuration: `IGV15_ISR` sets `P0=5`, `P1=3` and then programs loop pairs like `LSETUP(l1s,l1e) LC0=P0` immediately followed by `LSETUP(l1e,l1e) LC0=P1`, and later the same pattern for `LC1` in `m*` blocks. That means the second `LSETUP` collapses the active loop to a one-instruction or endpoint-only form, explicitly checking replacement semantics rather than true nesting.

Dependencies: same harness and macro includes as the prior file; uses EVT table installation plus `RAISE 15` to enter the test ISR. Stacks and small data regions are only setup support.

Integration role: sequencer regression test for how a later `LSETUP` targeting the same loop register overrides an earlier programmed loop, including endpoint-equals-start/end cases. The paired `l*` and `m*` sequences ensure both loop engines are covered.

Risks: like other loop PPM tests, it asserts success only implicitly via non-failure and `dbg_pass`; no state validation is performed. Some unusual constructions, such as programming the loop with `(end,end)`, are easy to simulate incorrectly if the model mishandles zero/one-instruction loops.

Study notes: this file is most useful for studying precedence rules between successive `LSETUP` writes to the same loop register, especially when the replacement start/end differs from the original.
