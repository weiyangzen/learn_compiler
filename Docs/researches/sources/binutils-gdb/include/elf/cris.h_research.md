# Research: sources/binutils-gdb/include/elf/cris.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/cris.h`
Purpose: CRIS ELF header defining relocations and `e_flags` for underscore naming and machine variant compatibility. Important symbols include basic/data/GOT/PLT relocations, a notably rich TLS relocation set (`R_CRIS_*_GD`, `*_TPREL`, `R_CRIS_DTPMOD`), and flags like `EF_CRIS_UNDERSCORE` and `EF_CRIS_VARIANT_*`. Dependencies/integration: includes `elf/reloc-macros.h`; comments map many relocations to BFD generic relocation meanings and explain assembler syntax, so this header doubles as compact ABI documentation. Risks/study notes: TLS semantics are described in prose here and rely on linker-generated reserved GOT slots, making this file unusually important to read closely when debugging CRIS TLS issues.
