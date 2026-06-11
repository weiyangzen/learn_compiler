# Research: sources/binutils-gdb/bfd/elf32-or1k.c

Source group: `group-000113-a6a0d9d8f840`
Grouped report: `Docs/researches/groups/group-000113-a6a0d9d8f840_research.md`

## `sources/binutils-gdb/bfd/elf32-or1k.c`
Purpose: Full OpenRISC 1000 ELF32 BFD backend. It defines relocation semantics, target hash/object extensions, TLS/PLT/GOT handling, dynamic relocation generation, ELF flag merging, and core-file note decoding.

Important symbols/configuration:
- Instruction/PLT helpers: `OR1K_MOVHI`, `OR1K_ADRP`, `OR1K_LWZ`, `OR1K_JR`, `PLT_ENTRY_SIZE`, `PLT_ENTRY_SIZE_LARGE`, `PLT_MAX_INSN_COUNT`.
- `or1k_elf_howto_table[]` is the central relocation descriptor table. It covers absolute, PC-relative, GOT/PLT, TLS, split-immediate, page-relative, and GNU vtable relocs.
- `or1k_reloc_map[]` maps generic `BFD_RELOC_*` codes to OR1K ELF relocation numbers.
- TLS state:
  - bitmask constants `TLS_GD`, `TLS_LD`, `TLS_IE`, `TLS_LE`
  - `TCB_SIZE`
  - per-symbol tracking in `struct elf_or1k_link_hash_entry::tls_type`
  - per-object local TLS tracking in `struct elf_or1k_obj_tdata::local_tls_type`.
- Linker-private state:
  - `struct elf_or1k_link_hash_table` adds `plt_count` and `saw_plta`.
  - `elf_or1k_plt_entry_size()` makes PLT entry size depend on relocation index size.
- Core backend routines:
  - lookup/setup: `or1k_reloc_type_lookup`, `or1k_reloc_name_lookup`, `or1k_info_to_howto_rela`
  - relocation math: `tpoff`, `or1k_initial_exec_offset`, `or1k_final_link_relocate`
  - link passes: `or1k_elf_check_relocs`, `or1k_elf_relocate_section`, `allocate_dynrelocs`, `or1k_elf_late_size_sections`
  - dynamic output: `or1k_write_plt_entry`, `or1k_elf_finish_dynamic_sections`, `or1k_elf_finish_dynamic_symbol`, `or1k_elf_adjust_dynamic_symbol`
  - ELF flags/machine handling: `or1k_elf_object_p`, `or1k_elf_final_write_processing`, `elf32_or1k_merge_private_bfd_data`.

Dependencies/integration role:
- Built on generic BFD ELF infrastructure: `elf-bfd.h`, `elf/or1k.h`, hash-table hooks, dynamic section helpers, relocation callbacks, garbage collection hooks, and `elf32-target.h`.
- Registers backend behavior through macro assignments at the bottom, wiring this file into the generic ELF target template.
- Integrates with dynamic linker conventions via `.got`, `.plt`, `.rela.*`, `DT_PLTGOT`, `DT_JMPREL`, `DT_PLTRELSZ`, and interpreter path `"/usr/lib/ld.so.1"`.

Risks:
- Local-dynamic TLS is explicitly unimplemented: `R_OR1K_TLS_LDM_*` and `R_OR1K_TLS_LDO_*` hard-fail.
- Several relocation paths rely on bit stealing in `got.offset` low bits to record initialization/TLS state; this is compact but fragile.
- `R_OR1K_GOT16` behavior changes if any `R_OR1K_GOT_AHI16` is seen in the section, so correctness depends on whole-section scan ordering.
- PC-relative/page-relative logic is subtle: `R_OR1K_PCREL_PG21` uses page deltas, `R_OR1K_SLO16/SLO13` patch split fields, and branch alignment issues return `bfd_reloc_dangerous`.
- Dynamic/non-PIC policy is strict; many relocations error out under PIC if used against dynamic symbols.

Study notes:
- Best reading order is `or1k_elf_check_relocs` -> `allocate_dynrelocs` -> `or1k_elf_late_size_sections` -> `or1k_elf_relocate_section` -> `or1k_elf_finish_dynamic_symbol/sections`.
- The backend’s main design pattern is “first count and classify, later allocate, then finally write.”
- Pay special attention to how TLS access mode influences GOT sizing and emitted dynamic relocs.
