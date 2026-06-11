# Research: sources/binutils-gdb/sim/testsuite/bfin/vit_max.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vit_max.s`
Focused regression for `VIT_MAX` forms from the PRM, checking both return value and accumulator `A0`/`A0.W` side effects under `ASL` and `ASR` variants. It is important because `VIT_MAX` is a compound DSP instruction with implicit decision-history output, so simulator arithmetic and accumulator bookkeeping both matter.
