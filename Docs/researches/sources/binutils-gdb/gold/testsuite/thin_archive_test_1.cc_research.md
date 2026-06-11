# Research: sources/binutils-gdb/gold/testsuite/thin_archive_test_1.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thin_archive_test_1.cc`
- Purpose: first node in chained-call thin-archive test.
- Symbols/deps: external `t2`, returns `(t2() << 4) | 1`. Integration: should be extractable from multiple archive arrangements. Risk/study: nibble-packing makes chain correctness easy to verify.
