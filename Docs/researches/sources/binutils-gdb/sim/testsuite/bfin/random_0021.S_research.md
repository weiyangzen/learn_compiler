# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0021.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0021.S`
- Purpose/integration: additional `(M, IU)` half-register saturation checks.
- Key mechanics: each case writes a saturated halfword result into `R?.H` while preserving the low half, then checks `ASTAT`.
- Risks/study notes: more focused on register writeback and halfword saturation than on accumulator totals.
