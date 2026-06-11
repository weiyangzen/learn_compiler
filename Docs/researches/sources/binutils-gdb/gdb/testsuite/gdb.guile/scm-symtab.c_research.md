# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-symtab.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-symtab.c`
Primary symtab test driver declaring external `func1`/`func2`, local `func`, global `qq`, and `main` with breakpoints before `func2` and exit. It integrates with `scm-symtab-2.c` to give Guile APIs multiple symtabs, cross-file references, and a global struct instance.
