# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0004.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0004.S`
- Purpose/integration: ensures accumulator-to-register moves and extracts do not write unrelated `ASTAT` bits.
- Key mechanics: checks `R4 = A0`, `R2.H = A1`, and `R5.L = A0 (IS)` against preseeded `ASTAT`.
- Risks/study notes: isolates move/extract side effects from MAC side effects.
