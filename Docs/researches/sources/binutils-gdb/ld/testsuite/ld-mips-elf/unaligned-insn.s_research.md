# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-insn.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-insn.s`
Recursive macro emits eight tiny function symbols each containing `.insn` plus `.hword 0`, making odd instruction boundaries in `.text`. Purpose is unaligned instruction-symbol target testing. Risk: symbol-at-halfword boundaries.
