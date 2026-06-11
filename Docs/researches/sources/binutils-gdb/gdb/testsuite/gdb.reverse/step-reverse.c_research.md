# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-reverse.c`
Broad reverse stepping target covering straight-line statements, recursive calls, direct calls, instruction stepping, and pass-by-value of a large struct likely lowered via memcpy. Globals and comments (`NEXT TEST`, `STEP TEST`, `RECURSIVE CALL`, etc.) are the key configuration because the debugger script will navigate by them.
