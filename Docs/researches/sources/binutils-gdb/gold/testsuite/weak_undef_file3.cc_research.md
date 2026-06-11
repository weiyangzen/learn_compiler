# Research: sources/binutils-gdb/gold/testsuite/weak_undef_file3.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_file3.cc`
- Purpose: archive member defining `weak_undef_1` for archive-search weak-undef tests.
- Symbols/config: `int weak_undef_1 = 1;`. Integration: should not be pulled solely by a weak undefined reference. Risk/study: simple archive-search trigger.
