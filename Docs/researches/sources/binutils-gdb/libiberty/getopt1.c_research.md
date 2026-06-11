# Research: sources/binutils-gdb/libiberty/getopt1.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/getopt1.c`
- Purpose: exposes `getopt_long` and `getopt_long_only` on top of `_getopt_internal`.
- Important symbols/configuration: tiny wrapper file with the same interface-version elision logic as `getopt.c`.
- Dependencies/integration: depends directly on `getopt.h` and the `_getopt_internal` symbol from `getopt.c`.
- Risks/study notes: behavior is wholly defined by `_getopt_internal`; this file is mainly ABI glue.
