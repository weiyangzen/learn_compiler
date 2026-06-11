# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-6.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-6.s`
Variant using `li` and `lw` with `%tprel_*` instead of `lui/addiu`; exercises alternate assembler expansion and relocation pairing. Depends on TLS symbols in `.tbss`. Study emitted reloc forms after macro expansion.
