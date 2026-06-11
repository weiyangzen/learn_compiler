# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file.c`
C driver declaring external `func3`/`func2`, local static `func`, wrapper `func1`, and `main`. It links against assembly files to test breakpointing by file/line across assembler-defined symbols; the C body mainly gives call paths into the asm routines.
