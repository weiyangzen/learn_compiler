# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0036.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0036.S`
- Purpose/integration: parallel MAC regression where `A1` and `A0` are updated simultaneously with different modifiers like `(M)` and `(FU)`.
- Key mechanics: each block uses paired operations such as `A1 -= ..., A0 += ...`, sometimes with a register extraction on one side, then validates both accumulators and `ASTAT`.
- Risks/study notes: excellent for uncovering cross-lane interference and incorrect shared-flag merge logic.
