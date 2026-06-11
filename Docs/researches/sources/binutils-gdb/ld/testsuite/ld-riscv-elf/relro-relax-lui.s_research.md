# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relro-relax-lui.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relro-relax-lui.s`
Purpose: RISC-V linker test for `RELRO` layout plus relaxation of an absolute `lui`/`addi` address materialization into `.rodata`. Key symbols are `_start` and synthetic `SymbolRodata` placed at `. + 0x1800` after a large `.align 10`; `.init_array` is present to force another alloc section and exercise segment boundaries. Dependency/integration: relies on linker relaxation rules for `%hi/%lo` against a symbol in read-only data. Risk/study note: this is highly layout-sensitive; the `.set` alias and section ordering are the whole test.
