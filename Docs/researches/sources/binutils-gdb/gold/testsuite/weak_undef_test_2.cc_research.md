# Research: sources/binutils-gdb/gold/testsuite/weak_undef_test_2.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_2.cc`
- Purpose: archive-search weak-undef test main.
- Symbols/config: weak externs `weak_undef_1/2`, pointers `p1/p2`, null/non-null checks in `main()`. Integration: verifies weak refs alone do not extract archive members, but `-u` forces extraction. Risk/study: precise about address and pointer initializers, not runtime values.
