# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_neg.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_neg.S`
Purpose: regression for negate instructions `-dreg (ns)` and `-dreg (s)`, including multi-issue with a memory load. The first case uses `r2 = -r1 (ns) || r3=[i0++]` and checks both the numeric result and `_AN`; the second negates `0x80000000` with saturation and expects `0x7fffffff` plus overflow bits. Integration role: negate datapath plus issue-slot interaction.
