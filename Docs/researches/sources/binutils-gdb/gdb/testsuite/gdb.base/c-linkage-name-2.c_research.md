# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/c-linkage-name-2.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/c-linkage-name-2.c`
Purpose: testcase for C symbols with explicit assembly linkage names that resemble C++ mangling. Important symbol is global `mundane asm ("symada__cS")`, plus `do_something` and `do_something_other_cu`; integration role is checking that GDB treats `DW_AT_linkage_name` correctly without inappropriate demangling.
