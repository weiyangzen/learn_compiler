# Research: sources/binutils-gdb/gdb/features/tic6x-c6xp.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/tic6x-c6xp.c`
Generated helper that appends the `org.gnu.gdb.tic6x.c6xp` feature to an existing target description. Important symbol is `create_feature_tic6x_c6xp`, which takes `result` and a starting `regnum`, adds `TSR`, `ILC`, and `RILC`, and returns the next regnum. It depends on `gdbsupport/tdesc.h` rather than the higher-level generated-pattern headers used by full target descriptions, so it is designed for composition by other generated code. Risk is simple but real: fragment order determines numbering.
