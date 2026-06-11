# Research: sources/binutils-gdb/gold/testsuite/two_file_test_2.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_2.cc`
- Purpose: second half/provider file for the two-file linkage suite.
- Symbols/config: definitions for `t1_2`, `v2`, `v3`, `v4`, `v5`, `f10`, `f11b`, `f12`, `f13`, `f14`, `f15`, `t17data`, `f18`. Integration: exposes code, data, common, string constants, and function-address identity across object boundaries. Risk/study: `v3`/`v5` are runtime-initialized by main to test common-symbol behavior.
