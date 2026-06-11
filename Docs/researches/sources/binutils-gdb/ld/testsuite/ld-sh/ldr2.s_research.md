# Research: sources/binutils-gdb/ld/testsuite/ld-sh/ldr2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/ldr2.s`
Companion SH input defining `.long bar` before label `bar:`. This creates a self-referential data relocation inside `.text`, useful for relocation or linker relaxation tests. Risk/study: symbol placement directly after the word makes the addend/layout sensitive to section concatenation.
