# Research: sources/binutils-gdb/bfd/elf64-mmix.c

Source group: `group-000125-d17289ab5935`
Grouped report: `Docs/researches/groups/group-000125-d17289ab5935_research.md`

## `sources/binutils-gdb/bfd/elf64-mmix.c`
- Purpose: MMIX ELF64 backend with substantial custom linker behavior: nontrivial relocations, instruction expansion, linker relaxation, PUSHJ stub generation, and allocation of linker-generated global registers for base-plus-offset addressing.
- Important symbols/configuration:
  - `_mmix_elf_section_data`: per-section extension holding either BPO metadata or GREG metadata, plus PUSHJ-stub accounting and warning throttles.
  - `bpo_reloc_section_info`, `bpo_reloc_request`, `bpo_greg_section_info`: the data model for `R_MMIX_BASE_PLUS_OFFSET` analysis and linker-generated global-register packing.
  - `elf_mmix_howto_table`: relocation definitions; unlike a simple backend, many entries use `mmix_elf_reloc` instead of generic relocation.
  - `mmix_elf_perform_relocation`: core instruction rewriting logic for `GETA`, conditional branches, `PUSHJ`, `JMP`, `ADDR19/27`, register relocs, and BPO output.
  - `mmix_elf_relocate_section` / `mmix_final_link_relocate`: final-link relocation drivers.
  - `mmix_elf_check_common_relocs`, `mmix_elf_check_relocs`, `_bfd_mmix_before_linker_allocation`, `_bfd_mmix_after_linker_allocation`, `mmix_elf_relax_section`: the relaxation/allocation pipeline.
  - Fake register-section machinery: `mmix_elf_reg_section`, `mmix_elf_symbol_processing`, `mmix_elf_section_from_bfd_section`, `mmix_elf_add_symbol_hook`, `mmix_elf_link_output_symbol_hook`.
- Dependencies/integration:
  - Depends on `elf/mmix.h` for relocation/section constants and `opcode/mmix.h` for instruction encodings such as `SETL`, `INCML`, `GO`, `PUSHGO`, `JMP`.
  - Uses generic ELF linker callbacks but overrides a large portion of the relocation and relaxation path.
  - Extends section-private ELF data and injects linker-created sections for allocated register contents.
- Risks / sharp edges:
  - Header TODOs admit missing relaxation improvements and stub deduplication.
  - Many failure paths use `_bfd_abort`, `BAD_CASE`, `FATAL_DEBUG`, or `abort()`, so malformed or unsupported cases often terminate hard.
  - The BPO machinery stores state via `info->base_file`, explicitly described as an abuse of a COFF-specific field.
  - Several behaviors are only approximated until later relaxation rounds; correctness depends on repeated relaxation converging.
  - Some modes intentionally degrade for non-ELF/non-mmo output with “dangerous” relocation errors rather than full support.
  - `mmix_elf_perform_relocation` assumes worst-case expanded instruction layouts are already present; relaxation and final relocation must stay in lockstep.
- Study notes:
  - The backend is best read as two intertwined subsystems: instruction-relocation expansion and linker-time resource allocation.
  - For reloc semantics, trace `elf_mmix_howto_table` -> `mmix_elf_reloc` / `mmix_final_link_relocate` -> `mmix_elf_perform_relocation`.
  - For linker state, trace `mmix_elf_check_common_relocs` -> `_bfd_mmix_before_linker_allocation` -> `mmix_elf_relax_section` -> `_bfd_mmix_after_linker_allocation`.
  - The fake `SHN_REGISTER` handling is important for symbol semantics and output conversion, even though no real register section is emitted in final output.
