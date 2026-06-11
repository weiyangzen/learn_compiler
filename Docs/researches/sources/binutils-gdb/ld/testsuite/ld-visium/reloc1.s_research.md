# Research: sources/binutils-gdb/ld/testsuite/ld-visium/reloc1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/reloc1.s`
Visium mixed relocation test. In `.data`, it emits byte/word/long differences and symbol refs (`data1-foo`, `text1`, `text2`, `abs1+0x10`); in `.text`, it uses `brr`, `moviq`, `movil`, `moviu`, `subi`, `addi` with `%l/%u` relocations and symbol differences. Integration is a broad survey of Visium relocation forms across code and data. Risk/study: companion `reloc2.s` provides the absolute and section symbols that complete the expressions.
