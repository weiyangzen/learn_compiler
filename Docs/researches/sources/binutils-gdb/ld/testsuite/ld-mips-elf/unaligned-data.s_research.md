# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-data.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-data.s`
Recursive macro emits 16 one-byte object symbols `bar@` in `.data` after aligned padding. Role is producer of deliberately unaligned data symbols. Study how relocation consumers behave for byte-aligned objects.
