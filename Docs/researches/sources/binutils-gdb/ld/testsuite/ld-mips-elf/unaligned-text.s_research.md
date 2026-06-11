# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-text.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-text.s`
Like `unaligned-data.s` but emits 16 one-byte object symbols in `.text`. Purpose is creating unaligned text-addressed object symbols for relocation consumers. Study symbol placement vs section alignment.
