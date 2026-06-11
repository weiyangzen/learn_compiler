# Research: sources/binutils-gdb/gold/testsuite/two_file_test_2_v1.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_2_v1.cc`
- Purpose: intentionally wrong alternate provider for incremental-link tests.
- Symbols/config: changed return/data values (`t1_2`, `v2`, `v4`, `f10`, `t17data`, `f18`) while structure stays the same. Integration: used to confirm incremental relink repairs stale content. Risk/study: all discrepancies are deliberate.
