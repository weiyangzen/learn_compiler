# Research: sources/binutils-gdb/bfd/elfnn-kvx.c

Source group: `group-000131-70c1ede562ed`
Grouped report: `Docs/researches/groups/group-000131-70c1ede562ed_research.md`

## `sources/binutils-gdb/bfd/elfnn-kvx.c`

KVX backend implementation for BFD’s `elfNN` target, parameterized by `ARCH_SIZE` (`32` or `64`). It wires KVX-specific relocation decoding, final relocation application, GOT/PLT management, TLS handling, linker stub generation, dynamic section sizing/finalization, ELF flag/machine selection, and backend registration via `elfNN-target.h`. This is core linker/loader plumbing for KVX ELF objects, not just object inspection.

Important configuration and constants:
- `ARCH_SIZE`, `LOG_FILE_ALIGN`, `GOT_ENTRY_SIZE`, `PLT_ENTRY_SIZE`, `PLT_SMALL_ENTRY_SIZE` control ABI-width-sensitive layout.
- `IS_KVX_TLS_RELOC`, `IS_KVX_TLS_RELAX_RELOC`, `ELIMINATE_COPY_RELOCS`, `KVX_ELF_ABI_VERSION`, `ELF_DYNAMIC_INTERPRETER`, `STUB_SUFFIX`, `STUB_ENTRY_NAME`.
- Instruction templates:
  - `elfNN_kvx_small_plt_entry` for PLT slots.
  - `elfNN_kvx_long_branch_stub` for out-of-range call veneers.
  - `INSN_NOP` used to rewrite unresolved weak calls.
- Relocation metadata is sourced by including `elfxx-kvx-relocs.h`, and backend hookup happens through `#define` aliases consumed by `elfNN-target.h`.

Important symbols and data structures:
- Reloc mapping/lookup:
  - `elfNN_kvx_bfd_reloc_from_howto`, `elfNN_kvx_bfd_reloc_from_type`, `elfNN_kvx_howto_from_bfd_reloc`, `elfNN_kvx_howto_from_type`, `elfNN_kvx_info_to_howto`.
  - `elf_kvx_reloc_map[]` bridges generic BFD relocs to KVX relocs.
- Object/link state:
  - `struct elf_kvx_obj_tdata` stores local-symbol GOT state plus warning toggles.
  - `struct elf_kvx_local_symbol` tracks per-local GOT type/refcount/offset.
  - `struct elf_kvx_link_hash_entry` extends ELF symbol hash entries with `plt_got_offset`, `got_type`, `stub_cache`.
  - `struct elf_kvx_link_hash_table` is the main KVX linker backend state: PLT sizing/template, GOT/REL sections, stub hash table, stub grouping, and relayout callbacks.
- Stub machinery:
  - `kvx_type_of_stub`, `elfNN_kvx_stub_name`, `elfNN_kvx_get_stub_entry`, `_bfd_kvx_add_stub_entry_in_group`, `kvx_size_one_stub`, `kvx_build_one_stub`.
  - `elfNN_kvx_setup_section_lists`, `elfNN_kvx_next_input_section`, `group_sections`, `elfNN_kvx_size_stubs`, `elfNN_kvx_build_stubs`.
- Relocation execution:
  - `elfNN_kvx_final_link_relocate` is the central dispatcher for static, PIC, PC-relative, GOT, PLT, and TLS relocations.
  - `elfNN_kvx_relocate_section` iterates relocs, resolves symbols, enforces TLS/non-TLS consistency, handles chained addends, and emits diagnostics.
  - `check_signed_overflow` is a custom overflow checker for multiword KVX reloc encodings because generic 32-bit field logic is insufficient.
- Dynamic linking:
  - `kvx_elf_create_got_section`, `elfNN_kvx_create_dynamic_sections`, `elfNN_kvx_allocate_dynrelocs`, `elfNN_kvx_late_size_sections`, `elfNN_kvx_finish_dynamic_symbol`, `elfNN_kvx_finish_dynamic_sections`.
  - `elfNN_kvx_create_small_pltn_entry` materializes PLT entries and `.rela.plt`.
- ELF identification/flags:
  - `elfNN_kvx_object_p`, `elfNN_kvx_set_private_flags`, `elfNN_kvx_merge_private_bfd_data`, `elfNN_kvx_print_private_bfd_data`, `elfNN_kvx_init_file_header`.

Dependencies and integration role:
- Depends on generic BFD/ELF internals: `elf-bfd.h`, `bfdlink.h`, `libbfd.h`, hash tables, symbol resolution macros, relocation writers like `_bfd_final_link_relocate`, `_bfd_kvx_elf_put_addend`, `_bfd_elf_append_rela`, `_bfd_elf_make_dynamic_reloc_section`.
- Depends on KVX-specific ABI definitions in `elf/kvx.h` and `elfxx-kvx.h`.
- Integrates as the KVX ELF backend by filling `bfd_elfNN_*` and `elf_backend_*` hooks, so linker behavior for KVX is largely defined here.

Risks and edge cases visible in the file:
- TLS relaxation is effectively disabled: `IS_KVX_TLS_RELAX_RELOC(R_TYPE) 0`; transition code exists but is inert.
- Multiple `abort()`/`BFD_ASSERT()` paths on inconsistent internal state; malformed or partially supported inputs may terminate rather than gracefully recover.
- Stub generation only supports `kvx_stub_long_branch`; unsupported stub cases abort.
- `elfNN_kvx_size_stubs` has a likely bug: `stubs_always_before_branch = group_size < 0;` but passes `stubs_always_before_branch` into `group_sections(..., bool stubs_always_after_branch)`, so the semantic naming is inverted and worth verifying.
- In GOT handling for local symbols, `bfd_put_64` is used unconditionally in one path even though the file supports 32-bit mode; this stands out against other `bfd_put_NN` usage.
- `elfNN_kvx_set_private_flags` silently accepts flag mismatches when `elf_flags_init(abfd)` is already set; no compatibility enforcement occurs there.
- `elfNN_kvx_merge_private_bfd_data` computes `flags_compatible` but never changes it from `true`; flag compatibility checks appear incomplete.
- Copy reloc elimination is disabled globally (`ELIMINATE_COPY_RELOCS 0`), so behavior is conservative.
- Several comments note untested or incomplete behavior: no real PLT0 entry, no TLS relax, only small-model PLT entries, no full handling for large-model PLT relaxation.

Study notes:
- Read this file in three passes:
  1. Reloc taxonomy and lookup: how `R_KVX_*` becomes `BFD_RELOC_KVX_*` and then a `howto`.
  2. Link-time dataflow: `check_relocs` -> GOT/PLT/stub sizing -> `late_size_sections` -> `relocate_section` -> dynamic finalization.
  3. Stub and PLT encoding details: how branch range limits, GOT slot addresses, and relocation patching build executable thunks.
- The most central routines for understanding behavior are `elfNN_kvx_check_relocs`, `elfNN_kvx_final_link_relocate`, `elfNN_kvx_size_stubs`, and `elfNN_kvx_finish_dynamic_symbol`.
- For ABI work, compare the width-sensitive macros (`NN`, `GOT_ENTRY_SIZE`, `bfd_put_NN`) with the few hardcoded-width operations to spot 32/64-bit asymmetries quickly.
