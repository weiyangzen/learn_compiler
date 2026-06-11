## `sources/binutils-gdb/bfd/elf-m10300.c`
- Purpose: full BFD ELF32 backend for Matsushita/Panasonic MN10300/AM33, covering relocation metadata, GOT/PLT/TLS handling, final relocation, linker relaxation, dynamic section emission, and architecture flag I/O.
- Important symbols/config: `elf32_mn10300_link_hash_entry` extends per-symbol state with `direct_calls`, prologue info (`stack_size`, `movm_args`, `movm_stack_size`), relaxation flags, and `tls_type`; `elf32_mn10300_link_hash_table` adds backend linker state and TLS LDM GOT bookkeeping; `elf_mn10300_howto_table[]` and `mn10300_reloc_map[]` define ELF/BFD relocation semantics.
- Dependencies/integration: plugs into generic ELF backend through many `#define elf_backend_*` hooks and `elf32-target.h`; relies heavily on BFD ELF helpers for hash tables, dynamic symbols, GC, reloc swapping, and section creation. Major execution path is `mn10300_elf_check_relocs` -> `mn10300_elf_relocate_section` -> `mn10300_elf_final_link_relocate`; relaxation is driven by `mn10300_elf_relax_section`.
- Risks: opcode rewriting is assert-heavy and pattern-based (`mn10300_do_tls_transition`, relaxation transforms), so malformed or unexpected instruction streams likely fail hard; `mn10300_elf_final_link_relocate` uses static state for `R_MN10300_SYM_DIFF`, which is simple but stateful; many branches depend on subtle PIC/local/visibility cases; manual section/symbol/reloc shifting in `mn10300_elf_relax_delete_bytes` is high-complexity and easy to regress.
- Study notes: trace TLS state transitions (`elf_mn10300_tls_transition`) together with GOT allocation in `check_relocs`; the prologue optimization pipeline is split between `compute_function_info`, hash-table finalization, and later byte deletion in relaxation; PLT/GOT emission is completed across `_bfd_mn10300_elf_create_dynamic_sections`, `_bfd_mn10300_elf_adjust_dynamic_symbol`, `_bfd_mn10300_elf_finish_dynamic_symbol`, and `_bfd_mn10300_elf_finish_dynamic_sections`.

## `sources/binutils-gdb/bfd/elf-properties.c`
- Purpose: generic GNU `.note.gnu.property` parsing, property list management, merge logic across inputs, note rewriting, and class-size conversion for output ELF files.
- Important symbols/config: property lists are kept sorted; `_bfd_elf_find_property`, `_bfd_elf_get_property`, and internal insert/remove helpers manage them; `_bfd_elf_parse_gnu_properties` parses note payloads; `elf_merge_gnu_properties` encodes merge semantics for stack size, no-copy-on-protected, memory sealing, and generic `UINT32_{OR,AND}` ranges; `_bfd_elf_link_setup_gnu_properties` is the main linker-time orchestrator.
- Dependencies/integration: depends on backend callbacks `parse_gnu_properties`, `merge_gnu_properties`, and `fixup_gnu_properties` for processor-specific handling; updates linker flags such as `extern_protected_data`, `nocopyreloc`, `indirect_extern_access`, and cached property booleans on the `bfd`.
- Risks: parse failures clear the entire property list rather than partially recovering; `_bfd_elf_get_property` aborts the process via `_exit` on OOM; `elf_find_and_remove_property` explicitly leaks removed nodes; merge behavior is nontrivial because missing `AND` properties force removal while missing `OR` properties may preserve or add entries.
- Study notes: the canonical output is always regenerated and re-sorted, even if inputs were unsorted; alignment differs by ELF class (4 vs 8); `GNU_PROPERTY_1_NEEDED_INDIRECT_EXTERN_ACCESS` has side effects beyond the property itself, including implied `NO_COPY_ON_PROTECTED`.

## `sources/binutils-gdb/bfd/elf-s390-common.c`
- Purpose: shared S/390 backend helpers used by both 32-bit and 64-bit ELF implementations, focused on IFUNC support, GOT/PLT geometry, reloc sorting policy, local per-symbol tables, and object attribute merging.
- Important symbols/config: `s390_is_ifunc_symbol_p` treats symbols as IFUNC either by `STT_GNU_IFUNC` or saved resolver address; GOT helpers (`s390_got_pointer`, `s390_got_offset`, `s390_gotplt_offset`) encode ABI assumptions; `s390_elf_create_ifunc_sections` and `s390_elf_allocate_ifunc_dyn_relocs` create/size `.iplt`, `.igot.plt`, `.rela.iplt`, and optional `.rela.ifunc`.
- Dependencies/integration: assumes surrounding S/390 backend types like `elf_s390_link_hash_table` and `elf_s390_link_hash_entry`; works with generic ELF hash tables, dynamic reloc lists, and object attribute APIs.
- Risks: IFUNC allocation mutates symbol identity and value for pointer-equality reasons, which is correct but subtle; GOT ordering helpers assert layout assumptions instead of tolerating unusual linker scripts; `s390_elf_allocate_ifunc_dyn_relocs` has many control-flow cases for PIE/PDE/shared/local handling and can silently discard precomputed dynamic reloc structures.
- Study notes: `elf_s390_elf_sort_relocs_p` intentionally avoids sorting code-section relocs to preserve TLS optimization patterns; `elf_s390_merge_obj_attributes` only visibly handles `Tag_GNU_S390_ABI_Vector` directly, then defers common GNU attribute merging to generic code.

## `sources/binutils-gdb/bfd/elf-s390.h`
- Purpose: tiny ABI-facing header that defines S/390 linker parameters shared between `ld` and `bfd`.
- Important symbols/config: `struct s390_elf_params` currently exposes only `pgste` (“tell the kernel to allocate 4k page tables”); `bfd_elf_s390_set_options` is the exported option bridge.
- Dependencies/integration: intended as a low-friction interface layer between command-line option handling and backend configuration.
- Risks: no validation or semantics are visible here; all behavior depends on the unseen implementation of `bfd_elf_s390_set_options`.
- Study notes: this file is purely interface surface, so actual impact should be studied where the setter is consumed.

## `sources/binutils-gdb/bfd/elf-sframe.c`
- Purpose: parse, track, merge, relocate, and emit `.sframe` sections during ELF linking.
- Important symbols/config: section-private state lives in `struct sframe_dec_info` / `struct sframe_enc_info` attached via `sec->sec_info`; helper accessors track per-function deletion and relocation metadata; `_bfd_elf_parse_sframe`, `_bfd_elf_merge_section_sframe`, `_bfd_elf_sframe_section_offset`, and `_bfd_elf_write_section_sframe` are the core stages.
- Dependencies/integration: depends on `sframe-api.h` and `sframe-internal.h`; integrates with generic ELF relocation cookies, section-discard logic, linker-created sections, and final section writing. Output state is stored on `elf_link_hash_table->sfe_info`.
- Risks: many assumptions are enforced with `BFD_ASSERT`, especially around relocation layout and function/FDE correspondence; `sframe_read_value` hardcodes 8-byte signed reads and even comments `FIXME endianness ??`; failures often mark the section `SEC_EXCLUDE`, so bad input silently drops unwind data after diagnostics.
- Study notes: this code distinguishes decoder-time per-input state from encoder-time merged output state; relocation handling is unusual because function-start fields are kept PC-relative inside SFrame records, and `_bfd_elf_sframe_section_offset` compensates for generic ELF relocation offset adjustment.

## `sources/binutils-gdb/bfd/elf-solaris2.c`
- Purpose: Solaris 2 ELF link hook for pruning ABI-mandated global symbol names from shared-library symbol imports.
- Important symbols/config: `elf_solaris2_global_syms[]` lists `_DYNAMIC`, `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`, `_edata`, `_end`, `_etext`; `elf_solaris2_add_symbol_hook` nulls those names when reading dynamic libraries.
- Dependencies/integration: used during symbol ingestion; depends on `is_solaris2_abi_global_sym` from the companion header and on `DYNAMIC` file flag checks.
- Risks: behavior is intentionally name-based and unconditional for matching shared-library symbols; it can affect dependency retention and symbol visibility in ways that are easy to miss without understanding the Solaris ABI rationale in the comment.
- Study notes: the main motivation here is avoiding accidental retention of as-needed shared libraries due to crt references to these special symbols.

## `sources/binutils-gdb/bfd/elf-solaris2.h`
- Purpose: companion header for Solaris 2 ELF support, exposing the symbol list and a conditional hook/helper surface.
- Important symbols/config: `elf_solaris2_global_syms[]`; inline `is_solaris2_abi_global_sym` does linear string matching; when `OBJ_MAYBE_ELF_SOLARIS2` is unset, the hook compiles to a no-op inline stub.
- Dependencies/integration: designed so generic code can always call `elf_solaris2_add_symbol_hook` without scattering ifdefs.
- Risks: exact-string matching means any ABI aliasing or alternate naming convention is out of scope.
- Study notes: this file is mostly build-configuration plumbing around the real behavior in `elf-solaris2.c`.

## `sources/binutils-gdb/bfd/elf-strtab.c`
- Purpose: ELF string table builder with reference counting, save/restore support for `--as-needed`, and suffix merging to reduce final string table size.
- Important symbols/config: `elf_strtab_hash_entry` tracks `len`, `refcount`, and either final `index` or suffix-parent pointer; `_bfd_elf_strtab_add`, `{add,del}ref`, `_bfd_elf_strtab_save/_restore`, `_bfd_elf_strtab_finalize`, and `_bfd_elf_strtab_emit` define the lifecycle.
- Dependencies/integration: uses BFD hash tables plus `qsort`; finalization mutates entries from logical indices to file offsets, and `_bfd_elf_strtab_offset` consumes refcounts while assigning output offsets.
- Risks: state transitions are destructive and phase-sensitive (`sec_size == 0` assertions before finalize, refcount decrement during offset lookup after finalize); suffix merging overloads `len` sign to encode state; removed/restored entries stay in the hash table with `len = 0`; the visible code includes a likely typo in `_bfd_elf_strtab_init` (`elf_strtab_hasn_entry`) that would be build-breaking if literal.
- Study notes: suffix merging sorts strings in reverse-character order so shorter strings can point inside longer ones; only referenced strings survive final output, and the empty string is special-cased at offset 0.

## `sources/binutils-gdb/bfd/elf-vxworks.c`
- Purpose: shared ELF support for VxWorks targets, mainly around magic GOT symbols, special dynamic sections/tags, and relocation rewriting for loader expectations.
- Important symbols/config: `elf_vxworks_gott_symbol_p` recognizes `__GOTT_BASE__` and `__GOTT_INDEX__`; `elf_vxworks_add_symbol_hook` temporarily weakens those symbols for PIC/shared cases; `elf_vxworks_create_dynamic_sections` may create `.rel[a].plt.unloaded`; `elf_vxworks_emit_relocs` rewrites some relocs against generated PLT-like definitions to section-relative form; TLS-specific dynamic tags are added/finalized by `elf_vxworks_add_dynamic_entries` and `elf_vxworks_finish_dynamic_entry`.
- Dependencies/integration: hooks into generic ELF dynamic-tag creation, output-symbol emission, final write processing, and relocation emission; depends on backend `default_use_rela_p`, `log_file_align`, and generic ELF hash-table symbols like `hgot`/`hplt`.
- Risks: magic-symbol handling is ABI-specific and string-based; the weak/global binding round-trip relies on both input and output hooks firing; relocation rewriting is subtle because it rewrites symbol relocs into section relocs for the VxWorks loader; the code visibly uses `ELF32_R_INFO/TYPE` in common helpers, so class assumptions merit checking in concrete target backends.
- Study notes: VxWorks adds nonstandard dynamic tags for `.tls_data` and `.tls_vars`; `_bfd_elf_maybe_vxworks_add_dynamic_tags` is the wrapper that preserves generic behavior outside VxWorks mode.

## `sources/binutils-gdb/bfd/elf-vxworks.h`
- Purpose: conditional declaration layer for VxWorks ELF hooks.
- Important symbols/config: declares symbol hooks, reloc emission, dynamic-section helpers, final-write hook, and `_bfd_elf_maybe_vxworks_add_dynamic_tags`; when `OBJ_MAYBE_ELF_VXWORKS` is unset, only the dynamic-tag wrapper remains as an inline generic fallback.
- Dependencies/integration: lets generic ELF code call VxWorks helpers without per-callsite preprocessor branching.
- Risks: the no-VxWorks fallback only covers dynamic-tag addition; other hooks simply disappear from the interface when the build flag is off.
- Study notes: this header is mostly build-time adaptation; substantive behavior lives in `elf-vxworks.c`.
