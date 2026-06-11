# Research: sources/binutils-gdb/bfd/elf32-m68k.c

Source group: `group-000109-1bceee5e8076`
Grouped report: `Docs/researches/groups/group-000109-1bceee5e8076_research.md`

## `sources/binutils-gdb/bfd/elf32-m68k.c`
- Purpose: full ELF32 backend for Motorola 68k/ColdFire-family targets. It covers relocation metadata, object/machine flag handling, dynamic linking (GOT/PLT/RELA), multi-GOT partitioning, TLS relocations, copy relocs, embedded relocation-table emission, and Linux core-note parsing.
- Important symbols/config:
  - `howto_table[]`: full relocation semantics for base relocations, GOT/PLT forms, GNU vtable relocs, and TLS relocations.
  - `reloc_map[]`, `rtype_to_howto`, `reloc_type_lookup`, `reloc_name_lookup`: bridge BFD reloc codes to ELF howto entries.
  - PLT descriptions:
    - `struct elf_m68k_plt_info`
    - templates for baseline m68k, ISA B, ISA C, and CPU32 (`elf_m68k_plt_info`, `elf_isab_plt_info`, `elf_isac_plt_info`, `elf_cpu32_plt_info`)
    - selected by `elf_m68k_get_plt_info`.
  - Linker hash extensions:
    - `struct elf_m68k_link_hash_entry` adds PC-relative relocation-copy accounting and GOT-entry linkage.
    - `struct elf_m68k_link_hash_table` adds PLT style and multi-GOT options/state.
  - Multi-GOT subsystem:
    - `struct elf_m68k_got`, `struct elf_m68k_got_entry`, `struct elf_m68k_multi_got`
    - helpers to classify GOT reloc type/offset size/slot count
    - partitioning/finalization via `elf_m68k_partition_multi_got`.
- Dependencies/integration:
  - Uses generic ELF/BFD dynamic-linker framework extensively: `*_create_dynamic_sections`, `*_adjust_dynamic_symbol`, `*_finish_dynamic_symbol`, `_bfd_final_link_relocate`, dynamic tag helpers, GC helpers.
  - Depends on target CPU feature mapping in `cpu-m68k.h` and relocation enums in `elf/m68k.h`.
  - Public helper declaration counterpart is `elf32-m68k.h`.
- Linking role:
  - `elf_m68k_check_relocs` scans input relocations to allocate GOT/PLT/dynamic reloc resources and build per-BFD GOT demand.
  - `elf_m68k_early_size_sections` partitions GOTs and chooses PLT style once output machine is known.
  - `elf_m68k_relocate_section` performs final relocation, including:
    - GOT pointer adjustment for single/negative/multi-GOT modes;
    - TLS model handling (`GD`, `LDM`, `LDO`, `IE`, `LE`, `DTPREL`, `TPREL`);
    - dynamic-reloc emission for PIC/shared links;
    - PLT resolution and copy-reloc support;
    - TLS/non-TLS misuse diagnostics.
  - `elf_m68k_finish_dynamic_symbol` and `elf_m68k_finish_dynamic_sections` emit concrete PLT/GOT/.rela content.
- Machine/object role:
  - `elf32_m68k_object_p` derives architecture/mach from ELF `e_flags`.
  - `elf_m68k_final_write_processing` performs the inverse, generating `e_flags` from chosen machine features.
  - `elf32_m68k_merge_private_bfd_data` merges architecture plus GNU object attributes, notably FP ABI compatibility.
- Extra tooling role:
  - `bfd_m68k_elf32_create_embedded_relocs` emits a compact runtime relocation table for `--embedded-relocs`, restricted to absolute `R_68K_32` data relocs.
  - `bfd_elf_m68k_set_target_options` selects GOT strategy: single, negative-offset, or multi-GOT.
  - `elf_m68k_grok_prstatus` / `elf_m68k_grok_psinfo` parse Linux/m68k core dump notes.
- Risks:
  - Multi-GOT logic is intricate and stateful; correctness depends on entry canonicalization, slot-range accounting, and offset finalization invariants.
  - Several paths use assertions rather than recoverable diagnostics for impossible states.
  - TLS GOT initialization differs between static and shared cases and between local/global symbols; this is a high-friction area for regressions.
  - PC-relative relocation-copy elision for `-Bsymbolic` and visibility changes is subtle and spread across scan/late-size/relocate phases.
  - PLT/GOT layouts are CPU-family-specific; wrong feature/mach selection would produce invalid stubs.
- Study notes:
  - The large design comment before multi-GOT support is essential; the implementation follows it closely.
  - A good reading order is: relocation tables -> hash extensions -> GOT partitioning -> `check_relocs` -> `relocate_section` -> dynamic finishers.
  - This file is effectively both an ABI definition and a linker implementation for m68k ELF.
