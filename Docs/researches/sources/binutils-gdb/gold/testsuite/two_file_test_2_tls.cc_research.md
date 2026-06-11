# Research: sources/binutils-gdb/gold/testsuite/two_file_test_2_tls.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_2_tls.cc`
- Purpose: TLS-flavored provider variant of `two_file_test_2.cc`.
- Symbols/config: adds `__thread int tls1 = 123` and returns it from `t1_2`; otherwise mirrors main provider. Integration: exercises two-file references when one provider symbol is TLS. Risk/study: only `t1_2` behavior differs materially.
