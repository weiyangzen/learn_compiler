# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0010.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0010.S`
- Purpose/integration: vector logical-left-shift regression for large immediate counts.
- Key mechanics: uses `R? = R? << imm (V, S)` with many seeds and verifies both shifted packed result and final `ASTAT`.
- Risks/study notes: count masking and packed-lane saturation behavior are the main targets.
