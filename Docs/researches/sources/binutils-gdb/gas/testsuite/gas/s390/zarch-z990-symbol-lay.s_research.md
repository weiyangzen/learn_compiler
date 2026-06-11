# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990-symbol-lay.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990-symbol-lay.s`
Purpose: symbol-resolution regression for `lay` with a far symbol. Symbols/config: `foo`, `.org 0x10000`, `bar`; `lay %r1,bar`. Dependencies/integration: relocation/range handling for long-displacement address-load. Risks/study: focused symbol-distance test.
