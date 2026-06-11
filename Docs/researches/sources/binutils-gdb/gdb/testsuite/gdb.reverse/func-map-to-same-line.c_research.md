# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/func-map-to-same-line.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/func-map-to-same-line.c`
Creates two empty callees and invokes `func1(); func2();` on one source line before a follow-up statement. Purpose is reverse-step/next behavior when multiple function calls share one line-table location.
