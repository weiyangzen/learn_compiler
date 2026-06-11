# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/load4.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/load4.s`
Purpose: manually places GOTPCRELX-family relocations on instructions that must not be relaxed (`adc`, `test`, `xchg`, `lsl`, vector stores). Integration role is negative testing for linker relaxation logic. Study note: comments explicitly state the intent; relocation tags are injected with `.reloc`.
