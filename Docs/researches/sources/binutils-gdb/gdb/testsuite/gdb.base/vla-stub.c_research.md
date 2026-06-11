# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub.c`
Creates an incomplete-type scenario by forward-declaring `struct dynamic_struct` and embedding only a pointer to it in `struct local_struct`. It also defines `struct static_struct` and a global `local_struct` object, giving GDB both complete and incomplete type references to inspect. Integration role is cross-TU type-stub resolution; risk is low but it depends on linkage with `vla-stub-define.c`.
