# Research: sources/binutils-gdb/sim/testsuite/bfin/vec-abs-3.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vec-abs-3.S`
Same `ABS (V)` ASTAT regression but with the high 16-bit lane at `0x8000`, expecting `0x7fff0000` and the same flag story as `vec-abs-2.S`. Integration role is lane-symmetry coverage for vector abs saturation.
