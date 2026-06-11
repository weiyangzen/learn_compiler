# Research: sources/binutils-gdb/bfd/elflink.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elflink.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elflink.c/chunk-60358c3635bb-00001-of-00002_research.md` |
| 2 | 262144-464992 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elflink.c/chunk-60358c3635bb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-60358c3635bb-00001-of-00002`

## sources/binutils-gdb/bfd/elflink.c (chunk 1/2)

**Purpose**

This chunk is the core ELF link-edit engine in BFD. It owns generic ELF linker behavior that sits between frontend link decisions (`bfd_link_info`) and target backends (`elf_backend_data`): symbol table merging, dynamic section creation, versioning, relocation loading/emission, archive/member discovery, dynamic symbol/hash table sizing, and ELF link-hash lifecycle.

**Important symbols and configuration**

- `struct elf_info_failed`: tiny traversal helper carrying `bfd_link_info *` plus a failure bit.
- `struct elf_link_hash_entry` / `struct elf_link_hash_table`: central mutable state for symbol resolution, dynamic symbol numbering, GOT/PLT bookkeeping, versioning, and loaded-library tracking.
- `struct bfd_link_info`: global link policy input. Visible flags heavily shape behavior here: `keep_memory`, `max_cache_size`, `emit_hash`, `emit_gnu_hash`, `enable_dt_relr`, `export_dynamic`, `dynamic`, `symbolic`, `new_dtags`, `execstack`, `noexecstack`, `gc_sections`, `warn_execstack`, `error_execstack`, `allow_undefined_version`, `stacksize`.
- `elf_backend_data`: most nontrivial operations are backend-dispatched. Key hooks used here include `elf_backend_create_dynamic_sections`, `elf_backend_hide_symbol`, `elf_backend_fixup_symbol`, `elf_backend_adjust_dynamic_symbol`, `elf_backend_merge_symbol_attribute`, `merge_symbol`, `check_relocs`, `record_xhash_symbol`, `elf_backend_archive_symbol_lookup`, `elf_backend_init_index_section`, `elf_backend_add_glibc_version_dependency`.
- Important ELF sections created/managed here: `.interp`, `.dynamic`, `.dynsym`, `.dynstr`, `.hash`, `.gnu.hash` / `.MIPS.xhash`, `.gnu.version*`, `.got`, `.got.plt`, `.plt`, `.rel[a].*`, `.relr.dyn`, `.dynbss`, `.data.rel.ro`.
- Important dynamic tags added here: `DT_NEEDED`, `DT_SONAME`, `DT_RPATH`/`DT_RUNPATH`, `DT_FILTER`, `DT_AUXILIARY`, `DT_AUDIT`, `DT_DEPAUDIT`, `DT_HASH`, `DT_GNU_HASH`, `DT_STRTAB`, `DT_SYMTAB`, `DT_STRSZ`, `DT_SYMENT`, `DT_VERDEF*`, `DT_VERNEED*`, `DT_FLAGS`, `DT_FLAGS_1`, `DT_PREINIT_ARRAY*`, `DT_INIT_ARRAY*`, `DT_FINI_ARRAY*`, `DT_INIT`, `DT_FINI`.

**Key implementation areas visible in this chunk**

- Memory/caching:
  - `_bfd_elf_link_keep_memory` disables relocation/symbol caching when mmap is preferred or cache budget is exceeded.
  - Relocations are read through `_bfd_mmap_read_temporary`, optionally cached in section data, and validated against symbol-table bounds.
- Symbol/section lookup helpers:
  - `_bfd_elf_get_link_hash_entry`, `_bfd_get_local_sym_section`, `_bfd_elf_section_for_symbol` protect against malformed symbol tables and indirect/warning hash nodes.
- Dynamic section creation:
  - `bfd_elf_link_create_dynamic_sections` creates the generic dynamic-linking section set.
  - `_bfd_elf_create_dynamic_sections` adds backend-oriented PLT/GOT/dynbss/copy-reloc sections.
  - `_bfd_elf_define_linkage_sym` materializes linker-defined ELF symbols like `_DYNAMIC`, `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`.
- Dynamic symbol bookkeeping:
  - `bfd_elf_link_record_dynamic_symbol`, `bfd_elf_link_record_local_dynamic_symbol`, `_bfd_elf_link_renumber_dynsyms`, `elf_finalize_dynstr`.
  - Forced-local symbols are renumbered before globals; section symbols and backend local dynsyms are included in ordering.
- Symbol merge logic:
  - `_bfd_elf_merge_symbol` is a major decision point handling ELF/non-ELF inputs, regular vs shared objects, weak/strong precedence, TLS mismatches, visibility/protected semantics, versioned/default symbols, common-symbol heuristics, plugin/LTO interactions, and override behavior.
  - `_bfd_elf_add_default_symbol` builds `foo -> foo@@VER` / `foo@VER` indirections for symbol versioning.
- Versioning:
  - `_bfd_elf_link_find_version_dependencies`, `_bfd_elf_link_assign_sym_version`, `_bfd_elf_link_hide_sym_by_version`, `elf_link_add_glibc_verneed`, `_bfd_elf_link_add_dt_relr_dependency`.
  - The code builds `.gnu.version_d` and `.gnu.version_r`, hides symbols per version scripts, and auto-adds glibc ABI dependencies like `GLIBC_ABI_DT_RELR`.
- Dynamic-symbol fixups:
  - `_bfd_elf_fix_symbol_flags`, `_bfd_elf_adjust_dynamic_symbol`, `_bfd_elf_adjust_dynamic_copy`, `_bfd_elf_dynamic_symbol_p`, `_bfd_elf_symbol_refs_local_p`.
  - These functions finalize locality, PLT need, copy-reloc placement, and protected/hidden behavior once all inputs are known.
- Input symbol ingestion:
  - `elf_link_add_object_symbols` is the main ELF object/shared-object import path.
  - It scans `.gnu.warning.*`, dynamic tags from input DSOs, symbol/version tables, as-needed rollback state, weak alias discovery, first-definition tracking, LTO/plugin special handling, and deferred `.symver` alias rewrites.
  - `elf_link_add_archive_symbols` performs archive-map driven repeated extraction with ELF-specific archive-symbol/version handling.
- Hash table output:
  - `bfd_elf_size_dynsym_hash_dynstr` sizes `.dynsym`, `.hash`, `.gnu.hash`/`.MIPS.xhash`, `.dynstr`.
  - GNU hash generation includes bloom filter construction, bucket sizing heuristics, optional MIPS translation-table recording, and base-symbol-first ordering.
- Link-hash lifecycle:
  - `_bfd_elf_link_hash_newfunc`, `_bfd_elf_link_hash_table_init`, `_bfd_elf_link_hash_table_create`, `_bfd_elf_link_hash_table_free`, `_bfd_elf_link_hash_copy_indirect`, `_bfd_elf_link_hash_hide_symbol`.

**Dependencies and integration role**

- This file is a generic ELF linker core for BFD/`ld`; backend targets plug architecture/ABI specifics through `elf_backend_data`.
- It depends heavily on ELF/BFD internals from `elf-bfd.h`, `bfdlink.h`, `libbfd.h`, `plugin.h`, `sframe-api.h`, plus string-table and version-table helpers elsewhere in BFD.
- It integrates with:
  - generic linker callbacks (`multiple_definition`, `multiple_common`, `notice`, `add_archive_element`, `fatal`, `einfo`, `examine_strtab`, `minfo`);
  - backend relocation scanners (`check_relocs`);
  - linker emulation stages (`bfd_elf_size_dynamic_sections`, `bfd_elf_size_dynsym_hash_dynstr`);
  - plugin/LTO flows via `BFD_PLUGIN`, `plugin_dummy_bfd`, `non_ir_ref_*`, `first_hash`.

**Risks and tricky behavior**

- State explosion: correctness depends on many interacting flags on each hash entry (`def_regular`, `def_dynamic`, `ref_dynamic`, `forced_local`, `dynamic_def`, `is_weakalias`, `versioned`, `protected_def`, `non_ir_ref_*`).
- Versioned-symbol handling is subtle: default/nondefault aliases, hidden versions, script-driven hiding, and indirection flips can easily mislead readers.
- As-needed DSO handling snapshots and restores the linker hash table and dynstr state; this is correctness-critical and easy to regress.
- Common-symbol heuristics for DSOs are explicitly heuristic, not guaranteed semantic truth.
- Visibility/protected/TLS logic can change whether a symbol is local, dynamic, copy-relocated, or PLT-bound; small condition changes can cause ABI regressions.
- Relocation readers guard against malformed inputs, but there are many fuzz/corrupt-object paths; several comments reference specific PRs/bug workarounds.
- The code mutates section lists and strips zero-sized dynamic sections late, then forces segment remapping.
- Plugin/LTO behavior is interleaved with normal ELF flows rather than isolated, raising maintenance risk.

**Study notes**

- Read this file as a pipeline:
  1. ingest symbols (`elf_link_add_object_symbols` / archive path),
  2. merge/fix flags,
  3. create dynamic sections,
  4. assign versions and dynamic-symbol indices,
  5. size `.dynsym`/hash/string tables,
  6. emit relocations and dynamic tags.
- The most important “control hubs” in this chunk are:
  - `_bfd_elf_merge_symbol`
  - `elf_link_add_object_symbols`
  - `bfd_elf_size_dynamic_sections`
  - `bfd_elf_size_dynsym_hash_dynstr`
- When studying behavior, track both `h` and `hi` in merge/version code: `hi` often refers to pre-resolution indirect/version wrapper state while `h` is the resolved real entry.
- This chunk ends inside `bfd_elf_match_symbols_in_sections`; section/symbol matching logic is incomplete in the provided view, so conclusions about that routine should be deferred until chunk 2.

### Chunk 2: `chunk-60358c3635bb-00002-of-00002`

## `sources/binutils-gdb/bfd/elflink.c` (chunk 2/2)

**Purpose:** This chunk is the ELF linker backend’s late-stage engine in BFD. It covers final symbol/relocation emission, complex relocation evaluation, section-discard and COMDAT handling, synthetic reloc generation, import-library output, and ELF garbage collection / discard passes.

**Important symbols and logic**
- `struct elf_final_link_info`: shared scratch/state for final link, including symbol string table, relocation buffers, local-symbol mapping arrays, and temporary per-input-file symbol/section caches.
- `bfd_elf_match_sections_by_type`, `_bfd_elf_check_kept_section`, `match_group_member`: section compatibility and “discarded section -> kept replacement” logic, especially for COMDAT/group/linkonce cases.
- Complex relocation pipeline:
  - `eval_symbol`, `resolve_symbol`, `resolve_section`, `set_symbol_value`
  - `decode_complex_addend`, `get_value`, `put_value`, `bfd_elf_perform_complex_relocation`
  - Visible design: relocation expressions are encoded in symbol names (`STT_RELC`/`STT_SRELC`) and addends; the linker recursively evaluates prefix expressions and patches bitfields in-place.
- Reloc rewriting/sorting:
  - `elf_link_adjust_relocs` rewrites relocation symbol indices after final symbol indices are known.
  - `elf_link_sort_relocs`, `elf_link_sort_cmp1`, `elf_link_sort_cmp2` implement combreloc-style sorting of dynamic relocations, prioritizing relative relocs and grouping by symbol/offset.
- Symbol table emission:
  - `elf_link_output_symstrtab`, `elf_link_swap_symbols_out`, `elf_link_output_extsym`
  - Handles forced-local globals, versioned names, dynamic symbol emission, `.hash`/`.gnu.version` updates, local symbol uniquification (`info->unique_symbol`), and special cases like `STT_GNU_IFUNC`, `STB_GNU_UNIQUE`, `STT_COMMON`.
- Final link driver:
  - `_bfd_elf_final_link` orchestrates section sizing, file positions, local/global symbol emission, relocation finalization, dynamic-section fixups, `.strtab`/`.symtab` writing, import-lib generation, EH frame/SFrame/object-attributes finishing, and backend hooks.
  - `elf_link_input_bfd` is the core per-input-file worker: reads locals once, maps/rewrites relocations, emits needed locals, handles merge/debug/EH/SFrame sections, and writes transformed section contents.
- GC/discard machinery:
  - Reloc-cookie helpers: `init_reloc_cookie*`, `fini_reloc_cookie*`
  - Mark/sweep: `_bfd_elf_gc_mark`, `_bfd_elf_gc_mark_reloc`, `_bfd_elf_gc_mark_extra_sections`, `elf_gc_sweep`, `bfd_elf_gc_sections`
  - Vtable pruning: `bfd_elf_gc_record_vtinherit`, `bfd_elf_gc_record_vtentry`, `elf_gc_propagate_vtable_entries_used`, `elf_gc_smash_unused_vtentry_relocs`
  - Post-GC metadata cleanup: `bfd_elf_discard_info`
- Dynamic-link finishing helpers:
  - `_bfd_elf_make_dynamic_reloc_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_elf_maybe_set_textrel`, `bfd_elf_define_start_stop`
  - Visible responsibilities include creating `.rel[a].*` sections, emitting DT_* tags, detecting `DT_TEXTREL`, and synthesizing `__start/__stop/.startof./.sizeof.` symbols.

**Dependencies / integration role**
- Deeply tied to BFD/ELF backend hooks: `elf_backend_data`, `bed->s->swap_*`, `elf_backend_relocate_section`, `finish_dynamic_symbol`, `finish_dynamic_sections`, `gc_mark_hook`, `action_discarded`, `emit_relocs`, and many special-section writers.
- Uses linker-global structures heavily: `bfd_link_info`, `elf_link_hash_table`, `elf_link_hash_entry`, section headers, symbol/version tables, and callback interfaces (`undefined_symbol`, `warning`, `einfo`, `ctf_*`).
- This chunk is effectively where abstract linker decisions become concrete ELF file layout and bytes on disk.

**Risks / study notes**
- Many code paths rely on sentinel values and mutable global linker state (`h->indx == -2/-3`, `symcount`, `target_index`, `kept_section`), so sequencing matters.
- Corrupt-input handling is mixed: some paths return clean errors, others `abort()` on invariant violations.
- Complex-relocation evaluation is recursive and string-driven; parsing, bit-width math, and signed/unsigned behavior are easy bug surfaces.
- `elf_link_input_bfd` and `_bfd_elf_final_link` are the highest-value study points: they explain how symbols, relocations, discarded sections, special sections, and backend hooks all meet.
- For GC behavior, follow the flow: `bfd_elf_gc_sections` -> mark hooks / reloc cookies -> extra debug/special section retention -> `elf_gc_sweep` -> `bfd_elf_discard_info`.
