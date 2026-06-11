# Research: sources/binutils-gdb/gold/testsuite/script_test_8.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_8.sh`
- Purpose: validates `SEGMENT_START` expressions when combined with `-Ttext/-Tdata/-Tbss`.
- Deps/role: expected addresses shift to `0x2000...` ranges. Risk/study: complementary to `script_test_7.sh`; together they document precedence rules.
