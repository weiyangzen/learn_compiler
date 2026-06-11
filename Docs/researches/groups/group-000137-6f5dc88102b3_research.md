## `sources/binutils-gdb/bfd/elfxx-tilegx.c`

Purpose: TILE-Gx ELF backend implementation for BFD/ld. This file defines relocation semantics, ELF hash-table extensions, GOT/PLT/TLS handling, dynamic section sizing/finalization, garbage-collection hooks, and final relocation application for both 32-bit and 64-bit TILE-Gx ELF variants.

Important symbols/configuration:
- `tilegx_elf_howto_table` and `tilegx_elf_howto_table2`: master relocation descriptors (`HOWTO`) for standard, TILE-Gx-specific, TLS, PLT/GOT, and GNU vtable relocs. The table contents encode overflow policy, PC-relative behavior, field width, and emitted relocation names.
- `tilegx_reloc_map`: maps generic BFD relocation codes to TILE-Gx ELF relocation numbers and their owning howto table.
- `struct tilegx_elf_link_hash_entry`: extends `elf_link_hash_entry` with `tls_type` state (`GOT_NORMAL`, `GOT_TLS_GD`, `GOT_TLS_IE`) used to reconcile TLS access models.
- `struct tilegx_elf_link_hash_table`: backend-wide configuration selected by ABI width, including word/rela sizes, relocation constructors, TLS relocation numbers, interpreter path, and `disable_le_transition`.
- ABI split is centralized in `tilegx_elf_link_hash_table_create`, choosing 32/64-bit helpers (`tilegx_elf_r_info_*`, `tilegx_put_word_*`, dynamic interpreter string, TLS reloc ids).
- PLT/GOT constants and raw instruction templates (`tilegx64_*`, `tilegx32_*`) are literal bundled instruction encodings used to synthesize loader stubs.

Dependencies:
- Core BFD/ELF infrastructure: `bfd.h`, `elf-bfd.h`, `elf/common.h`, `elf/internal.h`, generic helpers such as `_bfd_elf_*`, `bfd_elf_link_record_dynamic_symbol`, `RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_final_link_relocate`.
- TILE-Gx ISA-specific operand encoders from `opcode/tilegx.h`, especially `create_*` functions and bundle constants used in `reloc_to_create_func` and PLT/TLS instruction patching.
- ELF relocation number definitions from `elf/tilegx.h`.

Integration role:
- Lookup path: `tilegx_reloc_type_lookup`, `tilegx_reloc_name_lookup`, and `tilegx_info_to_howto_rela` connect generic BFD relocation handling to TILE-Gx-specific relocation metadata.
- Link planning: `tilegx_elf_check_relocs` scans input relocs to classify GOT/PLT/TLS needs, detect mixed TLS access modes, create dynamic relocation sections, and decide whether TLS GD/IE can be relaxed to LE or IE.
- Section sizing/allocation: `tilegx_elf_create_dynamic_sections`, `allocate_dynrelocs`, and `tilegx_elf_late_size_sections` compute `.got`, `.got.plt`, `.plt`, `.rela.*`, `.dynbss`, and `.interp` sizes and contents ownership.
- Final relocation: `tilegx_elf_relocate_section` performs the main link-time transformation. It rewrites TLS instruction sequences, initializes GOT entries, emits dynamic relocs when required, resolves PLT/GOT targets, and applies immediate-field relocations through `reloc_to_create_func`.
- Final emission: `tilegx_elf_finish_dynamic_symbol`, `tilegx_finish_dyn`, and `tilegx_elf_finish_dynamic_sections` materialize PLT/GOT entries, copy relocations, and dynamic tags.
- Miscellaneous backend hooks: `tilegx_elf_gc_mark_hook`, `tilegx_reloc_type_class`, `tilegx_additional_program_headers`, and `_bfd_tilegx_elf_merge_private_bfd_data`.

Risks:
- Table coupling is brittle: `tilegx_info_to_howto_rela`, `reloc_to_create_func`, and many range checks assume relocation enums remain densely ordered and aligned with table indices.
- TLS relaxation is stateful and subtle. `sec->sec_flg0` plus `disable_le_transition` encode legacy-sequence detection; incorrect detection could rewrite instructions into an invalid TLS model.
- GOT-entry initialization uses low-bit tagging (`offset | 1`) as an internal processed flag. This relies on alignment guarantees and is easy to misuse when modifying offset handling.
- PLT generation embeds raw instruction bytes and patches immediates manually. Any ISA encoding drift or mismatch with `create_*` helpers would silently corrupt trampolines.
- Dynamic relocation emission has many path-dependent conditions around PIC, symbolic binding, undefweak, and local/global resolution; regressions here would likely appear only under specific link modes.
- `tilegx_copy_bits` and instruction masking logic manipulate bundle bitfields directly; off-by-one or mask mistakes would be hard to diagnose.

Study notes:
- Start with `tilegx_elf_link_hash_table_create`, then `tilegx_elf_check_relocs`, `allocate_dynrelocs`, `tilegx_elf_relocate_section`, and `tilegx_elf_finish_dynamic_symbol`; that is the main lifecycle from scan to final emit.
- TLS handling is the most specialized logic. Follow `tilegx_tls_translate_to_le`, `tilegx_tls_translate_to_ie`, `tilegx_elf_tls_transition`, then the TLS cases in `check_relocs` and `relocate_section`.
- For ISA patching, connect `reloc_to_create_func` with the `create_*` helpers and the raw bundle templates/masks near the TLS instruction rewrite helpers.
- The file supports both ABI widths through function pointers and size fields rather than duplicated logic; many macros abstract that split.

## `sources/binutils-gdb/bfd/elfxx-tilegx.h`

Purpose: public internal header for the TILE-Gx ELF backend. It exposes the backend hook surface consumed by the generic BFD/ELF framework and other TILE-Gx backend glue code.

Important symbols/configuration:
- Declares all exported backend entry points with `ATTRIBUTE_HIDDEN`, including relocation lookup (`tilegx_reloc_type_lookup`, `tilegx_reloc_name_lookup`), relocation classification (`tilegx_reloc_type_class`), link hash creation, dynamic section lifecycle hooks, relocation execution, GC marking, PLT symbol calculation, and final dynamic symbol/section emission.
- Includes `elf/common.h` and `elf/internal.h`, so consumers get ELF core types such as `Elf_Internal_Rela`, `Elf_Internal_Sym`, `elf_reloc_cookie`, and relocation-class enums.

Dependencies:
- Tied directly to BFD internal type system: `bfd`, `asection`, `arelent`, `bfd_link_info`, `elf_link_hash_entry`, and ELF internal relocation/symbol structs.
- Its declarations match implementations in `elfxx-tilegx.c`; the header is effectively the contract between generic ELF backend plumbing and TILE-Gx-specific code.

Integration role:
- Defines the callable backend API expected during ELF link stages: relocation scanning, section sizing, relocation application, garbage collection, PLT/GOT finishing, and private-data merge validation.
- Keeps the TILE-Gx backend modular: users of this header do not need visibility into the file-local structures or helper routines in the `.c` file.

Risks:
- This header has no structural guards or comments beyond declarations, so correctness depends on signatures staying synchronized with the implementation and the backend registration site.
- Since most declarations are linker hook entry points, even small prototype drift would cause compile-time or subtle ABI-internal breakage.

Study notes:
- Read this header first to get the backend’s external surface, then map each declared hook to its implementation in `elfxx-tilegx.c`.
- The most central hooks for understanding behavior are `tilegx_elf_check_relocs`, `tilegx_elf_late_size_sections`, `tilegx_elf_relocate_section`, `tilegx_elf_finish_dynamic_symbol`, and `tilegx_elf_finish_dynamic_sections`.
