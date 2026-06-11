# Research: sources/binutils-gdb/gold/testsuite/start_lib_test_3.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/start_lib_test_3.c`
- Purpose: dead-member candidate for `--start-lib/--end-lib` test.
- Symbols/config: `static char t3[]` marked `used`. Role: presence lets test ensure unused members are not dragged in unnecessarily. Risk/study: `used` preserves emission into object, but linker may still discard the member.
