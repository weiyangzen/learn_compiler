# Research: sources/binutils-gdb/include/elf/arm.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/arm.h`
Purpose: ARM ELF ABI constant header covering header flags, ARM-specific section/program-header metadata, relocation numbers, EABI attributes, note/section names, and branch-type bit packing in symbols. Important symbols include `EF_ARM_*`/`EF_ARM_EABI_VER*`, `SHT_ARM_*`, `PF_ARM_*`, the large `elf_arm_reloc_type` enum with `FAKE_RELOC` aliases, EABI attribute tags under `#ifdef BFD_ARCH_SIZE`, and `ARM_GET_SYM_BRANCH_TYPE`/`ARM_SET_SYM_BRANCH_TYPE`. Dependencies/integration: relies on `elf/reloc-macros.h` and common ELF constants like `PT_LOPROC`, `STT_LOPROC`, `SHT_LOPROC`; this header is the canonical ABI map for ARM object readers, assemblers, linkers, and debuggers. Risks/study notes: there are many deprecated/obsolete relocations and flag conflicts preserved for compatibility, so numeric meaning is context-sensitive, especially across old ABI vs EABI and GNU aliases vs AAELF names.
