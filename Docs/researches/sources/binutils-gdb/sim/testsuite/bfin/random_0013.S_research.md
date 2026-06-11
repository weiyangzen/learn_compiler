# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0013.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0013.S`
- Purpose/integration: proves `(IH)` semantics are “saturate first, then round”.
- Key mechanics: mixes direct `A0 (IH)` extracts with MAC-plus-extract `(IH)` cases and expects saturated `0x7fff/0x8000` outputs plus matching `ASTAT`.
- Risks/study notes: ordering of saturation vs rounding is the whole point; a subtle implementation bug will fail many cases here.
