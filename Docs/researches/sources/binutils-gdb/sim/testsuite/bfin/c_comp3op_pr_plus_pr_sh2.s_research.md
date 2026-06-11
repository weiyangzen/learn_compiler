# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh2.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh2.s`
Purpose: same family as the previous file but for `Pdst = Pa + (Pb << 2)`. Symbols/config: identical structure with a different scale factor, including chained multi-step address expressions. Dependencies/integration: ensures decode/execution differs correctly between `<<1` and `<<2` pointer forms. Risks/study notes: useful pair with the `sh1` file when checking instruction-field decoding of scale bits.
