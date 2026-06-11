## `sources/binutils-gdb/bfd/elf32-nds32.h`
Purpose: NDS32 ELF32 backend support header for BFD. It mainly defines relocation flag encodings, helper macros, target-private data structures, and externs that the `.c` backend uses for relaxation, TLS handling, and link-time target options.

Important symbols/configuration:
- `R_NDS32_RELAX_ENTRY_*`, `R_NDS32_INSN16_*`, and `R_NDS32_RELAX_REGION_*` define bitfields stored in relocation addends for linker relaxation decisions.
- `enum { NDS32_LOADSTORE_* }` tags load/store relocation classes.
- `struct section_id_list_t` is a simple linked list for section IDs.
- `struct elf_nds32_link_hash_table` extends `elf_link_hash_table` with NDS32-specific linker options and state:
  - relaxation toggles like `relax_fp_as_gp`, `hyper_relax`, `load_store_relax`
  - TLS-desc bookkeeping: `tls_trampoline`, `next_tls_desc_index`, `num_tls_desc`
  - GOT/PLT sizing state: `sgotplt_jump_table_size`
  - `use_rel` chooses REL vs RELA behavior.
- Macros `nds32_elf_hash_table`, `elf32_nds32_compute_jump_table_size`, and `elf32_nds32_local_tlsdesc_gotent` are backend accessors.

Dependencies/integration role:
- Depends on core BFD/ELF types such as `bfd`, `asection`, `bfd_vma`, `bfd_link_info`, and target-private `elf_nds32_tdata`.
- Declares backend helpers like `elf32_nds32_check_relax_group`, `nds32_elf_unify_tls_model`, and 16/32-bit instruction conversion routines. This header is the ABI contract between NDS32 backend implementation files and generic ELF/BFD machinery.

Risks:
- Many semantics are encoded as magic bits inside `r_addend`; misuse or version drift can silently break relaxation/TLS processing.
- Comments note some values are “used by linker internally only,” so external consumers should not rely on stable numeric meaning.
- `FILE *sym_ld_script` in the hash table implies side-effectful output generation during linking.

Study notes:
- Read this as target metadata, not algorithmic logic.
- Focus first on the `elf_nds32_link_hash_table` fields, then map each relocation flag group to the specific relocation kinds named in comments.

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

## `sources/binutils-gdb/bfd/elf32-pj.c`
Purpose: Minimal picoJava ELF32 backend focused on relocation application and target registration. Compared with OR1K, this is a much smaller backend with mostly direct relocation handling.

Important symbols/configuration:
- `pj_elf_reloc()` performs actual relocation writes for several picoJava relocation types.
  - `R_PJ_DATA_DIR32` uses host/data endianness helpers.
  - Code relocations use big-endian helpers (`bfd_getb16/32`, `bfd_putb16/32`) regardless of data endianness.
  - `R_PJ_CODE_REL16`, `R_PJ_CODE_LO16`, `R_PJ_CODE_HI16` patch instruction fields directly.
- `pj_elf_howto_table[]` defines supported relocs, including GNU vtable metadata relocs.
- `pj_reloc_map[]` maps generic BFD reloc codes to picoJava ELF reloc numbers.
- Lookup/setup functions:
  - `pj_elf_reloc_type_lookup`
  - `pj_elf_reloc_name_lookup`
  - `pj_elf_info_to_howto`
- `pj_elf_final_write_processing()` forces `EF_PICOJAVA_ARCH` and `EF_PICOJAVA_GNUCALLS` into `e_flags`.

Dependencies/integration role:
- Uses generic BFD ELF plumbing from `bfd.h`, `bfdlink.h`, `elf-bfd.h`, and target-specific relocation IDs from `elf/pj.h`.
- Hooks into the common backend template via `elf32-target.h`.
- Uses generic relocated-section logic via `bfd_generic_get_relocated_section_contents`, so this file mainly customizes relocation semantics and target identity.

Risks:
- Comment explicitly says `pj_elf_reloc()` is “almost certainly incorrect for other ELF targets”; it is intentionally target-specific and somewhat ad hoc.
- Partial linking path simply bumps `reloc_entry->address`; no deeper transform is done.
- `R_PJ_CODE_REL32` exists in the howto table and mapping, but `pj_elf_reloc()` has no explicit `case` for it in the visible code, which suggests reliance on generic behavior may be incomplete or risky.
- Code/data endian split is easy to mishandle because instruction relocations are always treated as big-endian.

Study notes:
- This file is a good example of the older/smaller BFD backend style: one relocation function, one howto table, one mapping table, and a few target hooks.
- When reviewing, compare each `HOWTO` entry against `pj_elf_reloc()` to confirm every supported relocation has matching execution logic.
