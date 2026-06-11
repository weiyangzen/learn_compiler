# Research: sources/binutils-gdb/gold/testsuite/weak_undef_file4.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_file4.cc`
- Purpose: archive member defining `weak_undef_2`.
- Symbols/config: `int weak_undef_2 = 2;`. Integration: should be pulled when `-u weak_undef_2` is on the link line despite the source reference being weak. Risk/study: contrasts with file3.
