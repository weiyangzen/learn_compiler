# Research: sources/binutils-gdb/include/elf/bfin.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/bfin.h`
Purpose: Blackfin ELF header defining relocation IDs plus a small set of `e_flags` for PIC/FDPIC and L1 placement. Important symbols include relocation classes for PC-relative branches, immediates, GOT/fdesc/GOTOFF forms, a mini relocation-expression stack language (`R_BFIN_PUSH` through `R_BFIN_ADDR`), and flags like `EF_BFIN_PIC`, `EF_BFIN_FDPIC`, `EF_BFIN_CODE_IN_L1`. Dependencies/integration: includes `elf/reloc-macros.h`; consumers must understand both normal relocations and expression-style relocations in the `0xE0+` range. Risks/study notes: relocation numbering is discontinuous and mixes ABI relocations with GNU-only and expression opcodes, so tooling that assumes relocations always map directly to fixups will be wrong here.
