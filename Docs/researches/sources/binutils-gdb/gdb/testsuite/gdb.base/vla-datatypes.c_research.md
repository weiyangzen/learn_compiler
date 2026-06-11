# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-datatypes.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-datatypes.c`
VLA coverage fixture that allocates many VLA types in `vla_factory(int n)`, fills them, then records multiple `sizeof` results. Important symbols are `struct foo`, typedef `BAR`, the per-type VLA locals, and the `/* vlas_filled */` and `/* break_end_of_vla_factory */` markers. Integration role is debugger inspection of dynamic array types and sizes; risks are optimization or scope-sensitive loss of locals.
