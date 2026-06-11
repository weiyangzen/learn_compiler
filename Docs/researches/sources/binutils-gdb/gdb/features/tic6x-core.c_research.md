# Research: sources/binutils-gdb/gdb/features/tic6x-core.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/tic6x-core.c`
Generated helper for the base TI C6x core feature. `create_feature_tic6x_core` appends A0-A15, B0-B15, `CSR`, and `PC`, returning the next regnum for later fragments. It depends on `gdbsupport/tdesc.h` and is intended to be chained with GP/C6XP feature creators. Risk is that any change in order or count cascades into all composed profiles.
