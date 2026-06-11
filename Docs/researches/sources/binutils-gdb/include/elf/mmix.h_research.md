# Research: sources/binutils-gdb/include/elf/mmix.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/mmix.h`
- Purpose: MMIX ABI header covering relocations, section/symbol conventions for register-backed symbols, and MMO-specific constants.
- Important symbols: `SHN_REGISTER`, `.MMIX.reg_contents` naming constants, `MMIX_LOC_SECTION_START_SYMBOL_PREFIX`, and `MMIX_START_SYMBOL_NAME` describe nonstandard symbol/section protocols used at link time.
- Integration role: Optionally declares linker hooks (`_bfd_mmix_*`) when `BFD_ARCH_SIZE` is present, so the header bridges raw ELF constants and MMIX-specific linker phases.
- Risks/study notes: MMIX uses ELF sections to model architectural registers and special spec-data streams; this is more than ordinary relocation numbering. Comments imply strict value ranges for register-backed symbols that backends must validate.
