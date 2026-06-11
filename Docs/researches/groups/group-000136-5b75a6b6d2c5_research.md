## `sources/binutils-gdb/bfd/elfxx-sparc.c`
Purpose: core SPARC ELF backend implementation for BFD/linker paths shared across SPARC ABIs. It defines relocation semantics, SPARC-specific linker hash/object state, GOT/PLT/TLS handling, dynamic section sizing/finalization, relaxation, object attribute merging, and machine selection from ELF flags/attributes.

Important symbols and configuration:
- `init_insn_reloc`, `sparc_elf_wdisp16_reloc`, `sparc_elf_wdisp10_reloc`, `sparc_elf_hix22_reloc`, `sparc_elf_lox10_reloc`: custom instruction relocation helpers for relocations that need bitfield-aware instruction patching rather than generic relocation.
- `_bfd_sparc_elf_howto_table[]`: the central relocation descriptor table. It binds each `R_SPARC_*` type to size, shift, masks, overflow policy, and relocation function. This is the ABI contract for SPARC reloc support.
- `_bfd_sparc_elf_reloc_type_lookup`, `_bfd_sparc_elf_reloc_name_lookup`, `_bfd_sparc_elf_info_to_howto_ptr`, `_bfd_sparc_elf_info_to_howto`: mapping between BFD relocation codes, ELF relocation numbers, names, and `reloc_howto_type`.
- `_bfd_sparc_elf_link_hash_entry`: extends `elf_link_hash_entry` with SPARC TLS/GOT state: `tls_type`, `has_got_reloc`, `has_old_style_got_reloc`, `has_non_got_reloc`.
- `_bfd_sparc_elf_obj_tdata`: per-object extension tracking local GOT TLS types and whether TLS GD relocs were seen.
- `_bfd_sparc_elf_link_hash_table_create`: installs ABI-dependent function pointers and constants for 32/64-bit behavior (`put_word`, `r_info`, `r_symndx`, relocation kinds, PLT entry builder, interpreter path, word sizes).
- `sparc32_plt_entry_build`, `sparc64_plt_entry_build`: build runtime PLT instruction sequences; 64-bit code has a split path for “small” vs “large” PLT layouts.
- TLS helpers: `sparc_elf_tls_transition`, `dtpoff_base`, `tpoff`, `gdopoff`, `gdop_relative_offset_ok`.
- Linker passes: `_bfd_sparc_elf_check_relocs`, `_bfd_sparc_elf_adjust_dynamic_symbol`, `allocate_dynrelocs`, `_bfd_sparc_elf_late_size_sections`, `_bfd_sparc_elf_relocate_section`, `_bfd_sparc_elf_finish_dynamic_symbol`, `_bfd_sparc_elf_finish_dynamic_sections`.
- VxWorks-specific paths: `sparc_vxworks_*` helpers, alternate PLT encodings, `.rela.plt.unloaded` support.
- `_bfd_sparc_elf_object_p`: derives `bfd_mach_*` from ELF header flags plus GNU object attributes (`Tag_GNU_Sparc_HWCAPS/HWCAPS2`).
- `_bfd_sparc_elf_merge_private_bfd_data`: OR-merges SPARC hardware capability attributes into the output object.

Dependencies:
- BFD core/linker APIs: `bfd.h`, `bfdlink.h`, `elf-bfd.h`, `libbfd.h`.
- SPARC ELF/opcode definitions: `elf/sparc.h`, `opcode/sparc.h`.
- Backend-private interface from `elfxx-sparc.h`.
- Optional VxWorks integration via `elf-vxworks.h`.
- Uses ELF backend tables and macros heavily (`get_elf_backend_data`, `elf_hash_table`, `bfd_elf_*`, `RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_final_link_relocate`, etc.).

Integration role:
- This is the architecture backend that plugs into generic ELF linker infrastructure. Generic code decides when to call backend hooks; this file supplies SPARC-specific answers for relocation classification, dynamic linking policy, TLS relaxation, PLT/GOT layout, garbage-collection marking, and output ELF metadata.
- It bridges generic ELF templates with SPARC ABI rules for both 32-bit and 64-bit targets, and carries OS-specific deviations for VxWorks.

Risks and sharp edges:
- Many relocation paths rely on encoded instruction bitfields and exact masks; off-by-one or wrong signedness would silently corrupt code generation.
- TLS handling is stateful and multi-pass; `sparc_elf_tls_transition` plus per-symbol/local GOT `tls_type` can easily regress if a new relocation kind is added incompletely.
- Several code paths distinguish executable/shared/PIE/local/undefined-weak/STT_GNU_IFUNC/VxWorks; correctness depends on these predicates staying aligned across passes.
- Uses low-bit tagging in GOT offsets to mean “already initialized”; easy to misuse if later code assumes raw offsets.
- `R_SPARC_REV32` compatibility with old assembler usage is subtle and only partly inferred from relocation patterns.
- 64-bit large-PLT layout is nontrivial: block/chunk math and pointer side tables need close review for bounds and alignment.
- Error policy intentionally suppresses some overflows for `.stab`/discarded sections and some undefined weak PC-relative cases; debugging linker issues requires knowing these exceptions.

Study notes:
- Read in pass order: relocation descriptors -> hash/object state -> `check_relocs` -> `late_size_sections` -> `relocate_section` -> `finish_dynamic_symbol/sections`.
- For TLS, track one symbol through GD/IE/LE transitions and how GOT entries plus dynamic relocs are emitted.
- For IFUNC, compare local vs global handling: special local hash table, `.iplt/.rela.iplt`, `R_SPARC_JMP_IREL`/`R_SPARC_IRELATIVE`.
- For ABI understanding, `_bfd_sparc_elf_howto_table` and `_bfd_sparc_elf_relocate_section` are the highest-signal anchors.

## `sources/binutils-gdb/bfd/elfxx-sparc.h`
Purpose: SPARC ELF backend private header shared by SPARC ELF implementation units. It defines SPARC-specific section/link-hash extensions and declares the backend hook surface used by the generic ELF target machinery.

Important symbols and configuration:
- `struct _bfd_sparc_elf_section_data`: extends per-section ELF data with `do_relax` and `reloc_count`.
- Macros `sec_do_relax(sec)` and `canon_reloc_count(sec)`: typed accessors into `used_by_bfd` section-private state.
- `struct _bfd_sparc_elf_app_reg`: metadata for SPARC application register symbols (`bind`, `shndx`, source `abfd`, optional `name`).
- `struct _bfd_sparc_elf_link_hash_table`: SPARC-specific linker hash table extension.
  - Holds `tls_ldm_got` as either refcount or assigned GOT offset.
  - Stores local IFUNC support structures: `loc_hash_table`, `loc_hash_memory`.
  - Stores VxWorks-only `.rela.plt.unloaded` section pointer `srelplt2`.
  - Encapsulates ABI-specific function pointers and constants: word writer, `r_info` builder, symbol-index extractor, PLT builder, interpreter path, alignment, word/RELA sizes, TLS relocation numbers.
  - `app_regs[4]` supports 64-bit `STT_REGISTER` dynamic symbol emission.
- `_bfd_sparc_elf_hash_table(p)`: checked cast from generic `link_info->hash` to SPARC backend hash table based on `SPARC_ELF_DATA`.

Dependencies:
- `elf/common.h` and `elf/internal.h` for ELF core types and backend-private structures.
- Coupled directly to generic BFD/ELF internals: `struct elf_link_hash_table`, `Elf_Internal_Rela`, `Elf_Internal_Sym`, `asection`, `bfd_link_info`.

Integration role:
- Serves as the contract between `elfxx-sparc.c` and any SPARC ELF target wrappers. The generic ELF target template can call the declared hook functions, while SPARC source files share exact layouts for section-private and link-private data.
- Encodes the backend’s ABI split strategy: callers do not hardcode 32/64-bit details; they use function pointers and constants stored in the SPARC hash table.

Risks and study notes:
- The header exposes backend-private structure layout, so field ordering/name changes are ABI-sensitive within BFD internals.
- `tls_ldm_got` being a union means callers must know whether they are in counting or placement phase.
- Good entry points for understanding the backend interface are the prototypes grouped here: they map almost one-for-one to generic ELF backend hook slots.

## `sources/binutils-gdb/bfd/elfxx-target.h`
Purpose: generic macro/template header that materializes an ELF `bfd_target` definition and `elf_backend_data` table for a specific backend. It provides defaults for nearly every ELF backend hook and emits big-endian and/or little-endian target descriptors based on preprocessor configuration.

Important symbols and configuration:
- Large set of `#ifndef` defaults for `bfd_elfNN_*` operations and `elf_backend_*` hooks. Backends override selectively before including this template.
- Link-mode switch:
  - If `elf_backend_relocate_section` is defined, the target uses full ELF linker infrastructure (`_bfd_elf_link_hash_table_create`, `bfd_elf_link_add_symbols`, `_bfd_elf_final_link`, `TARGET_MERGE_SECTIONS true`).
  - Otherwise it falls back to generic linker support.
- ELF policy defaults:
  - GOT/PLT behavior (`elf_backend_want_got_plt`, `elf_backend_plt_readonly`, `elf_backend_want_plt_sym`, `elf_backend_plt_alignment`, etc.).
  - Dynamic relocation form (`elf_backend_may_use_rel_p`, `elf_backend_may_use_rela_p`, `elf_backend_rela_plts_and_copies_p`).
  - GC, object attributes, GNU properties, TLS alignment, stack alignment, execstack default, mmap use.
- `static const struct elf_backend_data elfNN_bed`: assembled backend vtable/config blob passed through `bfd_target.backend_data`.
- `TARGET_BIG_SYM` / `TARGET_LITTLE_SYM`: fully instantiated `bfd_target` objects for big-/little-endian ELF targets, wiring byte-swap routines, jump tables, format probes, and `elfNN_bed`.

Dependencies:
- Depends on the includer predefining architecture-specific macros such as `ELF_ARCH`, `ELF_MACHINE_CODE`, `ELF_MAXPAGESIZE`, target names/symbols, and any backend overrides.
- Relies on wide BFD ELF internals: `_bfd_elf_*`, `bfd_elf_*`, jump-table macros, `struct elf_backend_data`, `struct bfd_target`.

Integration role:
- This is the generic scaffolding that turns backend-specific hook functions into concrete BFD targets. SPARC code such as `elfxx-sparc.c` supplies overrides and hook implementations; this template publishes them through the standard `bfd_target` interface used everywhere else in BFD.
- It is the main indirection layer between architecture backend code and the rest of the linker/object-file framework.

Risks and study notes:
- Behavior is highly macro-driven; understanding a concrete target requires knowing which defaults were overridden before inclusion.
- Duplicate/overlapping defaults can hide backend omissions: if a SPARC hook is not defined, generic behavior may silently apply.
- Best studied by tracing from a concrete target include site: identify macro overrides first, then read `elfNN_bed` and the generated `TARGET_*_SYM` objects to see what the backend actually exposes.
