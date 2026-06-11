# Research: sources/binutils-gdb/bfd/elf32-tilegx.c

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tilegx.c`
- Purpose: thin 32-bit ELF BFD target wrapper for TILE-Gx, mostly binding shared TILE-Gx backend logic from `elfxx-tilegx.h` into the 32-bit target and adding Linux core-note decoding.
- Important symbols/config:
  - `tilegx_elf_grok_prstatus` and `tilegx_elf_grok_psinfo` parse core dump NOTE payloads into BFD core fields and create `.reg` pseudosections.
  - Target constants set architecture/machine/page sizes and endianness variants: `bfd_arch_tilegx`, `EM_TILEGX`, `ELF_MAXPAGESIZE`, `ELF_COMMONPAGESIZE`, big/little target names.
  - Backend wiring delegates almost everything substantive to shared helpers such as `tilegx_reloc_type_class`, `tilegx_elf_check_relocs`, `tilegx_elf_relocate_section`, `tilegx_elf_finish_dynamic_sections`, and `tilegx_additional_program_headers`.
- Dependencies/integration:
  - Directly depends on `elfxx-tilegx.h` for shared relocation/linker implementation and `elf32-tilegx.h` for Linux core-note structure layout constants.
  - Integration is through `elf32-target.h` plus BFD backend macro contracts.
- Risks:
  - Core-note decoding trusts exact structure sizes/offsets from the paired header; ABI drift in note layouts would make parsing silently fail.
  - Since almost all logic is delegated, behavior understanding requires reading the shared `elfxx-tilegx` implementation; this file alone is mostly binding glue.
- Study notes:
  - Treat this as a target registration file, not the main algorithmic backend. The only local logic of interest is NOTE parsing.
