# Research: sources/binutils-gdb/gdb/features/tic6x-gp.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/tic6x-gp.c`
Generated helper that appends the general-purpose extension bank `A16`-`A31` and `B16`-`B31`. `create_feature_tic6x_gp` mirrors the core helper pattern and returns an updated `regnum`. Integration role is additive composition for C64x/C64x+ profiles. Risk is again numbering dependence on call order.
