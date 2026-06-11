# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-next.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-next.c`
Checks that reverse-finish lands at the first instruction of the caller’s source line, including PowerPC LEP/GEP distinctions documented in comments. `function1` deliberately calls `function2` through a function pointer and `main` invokes `function1` both directly and indirectly, making ABI entry-point behavior the core study note.
