# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/ms1.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/ms1.c`
Auxiliary file for `machinestate.c`, exporting `hide(int)` so the compiler cannot easily optimize away state changes in the main test file. It is intentionally trivial but important for cross-TU optimization barriers.
