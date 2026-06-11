# Research: sources/binutils-gdb/gold/testsuite/start_lib_test_2.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/start_lib_test_2.c`
- Purpose: second library member providing `t2()`.
- Symbols/config: empty `t2`. Integration: should be pulled because `t1` references it within the start-lib block. Risk/study: intentionally no side effects.
