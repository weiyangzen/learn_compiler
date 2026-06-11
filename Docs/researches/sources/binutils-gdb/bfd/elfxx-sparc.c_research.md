# Research: sources/binutils-gdb/bfd/elfxx-sparc.c

Source group: `group-000136-5b75a6b6d2c5`
Grouped report: `Docs/researches/groups/group-000136-5b75a6b6d2c5_research.md`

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
