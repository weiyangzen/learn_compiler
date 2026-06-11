# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-watchpoint-downgrade.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-watchpoint-downgrade.c`
Very small data-layout fixture: defines `struct struct_type { unsigned long long array[100]; }` and global `global_var`, then empty `main`. Purpose is to give GDB a large aligned watchable object for hardware/software watchpoint downgrade tests. No dependencies or behavior beyond object layout. Study note: only the global symbol and size matter.
