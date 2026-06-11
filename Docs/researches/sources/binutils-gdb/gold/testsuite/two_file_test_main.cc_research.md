# Research: sources/binutils-gdb/gold/testsuite/two_file_test_main.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_main.cc`
- Purpose: main harness for the standard two-file tests.
- Symbols/config: initializes common-like `v3` and copies `v4` into `v5`, then `assert`s a long list of test functions. Integration: single runtime oracle spanning multiple linkage patterns. Risk/study: visible harness omits `t14` and `t15`, so string constant tests may be exercised elsewhere or not at runtime in this subset.
