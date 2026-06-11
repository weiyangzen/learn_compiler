# Research: sources/binutils-gdb/gold/testsuite/two_file_test_tls.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_tls.cc`
- Purpose: TLS-aware main harness variant for two-file tests.
- Symbols/config: extern `__thread int tls1`, same common-data initialization and asserts as normal harness plus `assert(tls1 == 123)`. Integration: verifies normal cross-file tests still pass when one provider symbol is TLS. Risk/study: same omission of `t14/t15` applies.
