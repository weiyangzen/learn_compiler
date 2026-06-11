# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/pcrel.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/pcrel.s`
Purpose: positive `@pcrel` relocation emission test. Important symbols: global `foo`, literal `.Lit0`, local labels `1`, `.L2`; uses `.word/.long/.4byte` with `@pcrel`. Dependencies/integration: validates allowed PC-relative relocation generation in data/literal contexts. Risks/study: complements `err-pcrel.s` by showing accepted forms.
