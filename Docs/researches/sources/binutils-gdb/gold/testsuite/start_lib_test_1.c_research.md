# Research: sources/binutils-gdb/gold/testsuite/start_lib_test_1.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/start_lib_test_1.c`
- Purpose: first member for `--start-lib/--end-lib` test; `t1()` calls `t2()`.
- Symbols/deps: external `t2`. Integration: ensures archive-like on-command-line grouping resolves internal references. Risk/study: no runtime oracle here; linkage is the point.
