# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/imported-unit-bp-main.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/imported-unit-bp-main.c`
Tiny driver declaring `extern int func(void);` and calling it from `main`. Its role is linking against `imported-unit-bp-alt.c` when the test needs a separate main CU; dependencies are explicit and minimal.
