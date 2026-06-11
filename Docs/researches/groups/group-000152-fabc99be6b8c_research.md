## `sources/binutils-gdb/bfd/xcofflink.c`

Purpose: this is the main BFD/XCOFF linker backend for POWER/PowerPC. It owns XCOFF-specific symbol ingestion, csect splitting, archive/shared-object handling, garbage collection, `.loader`/`.debug`/`.gl`/`.tc`/`.ds` section creation, TOC and function-descriptor synthesis, stub generation, and the final symbol/reloc/file emission path.

Important symbols and configuration:
- Core state structs: `xcoff_link_hash_table`, `xcoff_final_link_info`, `xcoff_link_section_info`, `xcoff_archive_info`, `xcoff_import_file`.
- `xcoff_link_hash_table` extends the generic linker hash with XCOFF-only state: stub hash, loader/debug sections, TOC/linkage/descriptor sections, import-file list, archive cache, `file_align`, `textro`, `rtld`, `gc`, size list, and “special sections” like `_text`/`_end`.
- Public BFD entry points implemented here include `_bfd_xcoff_bfd_link_hash_table_create`, `_bfd_xcoff_bfd_link_add_symbols`, `_bfd_xcoff_bfd_final_link`, `_bfd_xcoff_define_common_symbol`, and dynamic symbol/reloc canonicalization helpers.
- Loader-section logic is central: `xcoff_get_ldhdr`, `_bfd_xcoff_get_dynamic_*`, `xcoff_size_loader_section`, `xcoff_build_loader_section`, `xcoff_build_ldsym`, `xcoff_create_ldrel`.
- Csect decomposition is driven by `xcoff_link_add_symbols`; it converts XCOFF symbol-table csects into synthetic BFD sections, redistributes relocs/line numbers, and records per-symbol/per-csect mappings.
- GC/auto-export/import behavior is driven by symbol flags such as `XCOFF_MARK`, `XCOFF_DEF_REGULAR`, `XCOFF_DEF_DYNAMIC`, `XCOFF_IMPORT`, `XCOFF_EXPORT`, `XCOFF_DESCRIPTOR`, `XCOFF_LDREL`, `XCOFF_SET_TOC`, `XCOFF_CALLED`.
- 32/64-bit differences are handled repeatedly via `bfd_xcoff_is_xcoff32/64`, affecting TOC entry width, descriptor size, relocation sizes, and loader/debug string handling.

Dependencies:
- Heavy dependence on BFD/COFF/XCOFF internals from `bfd.h`, `bfdlink.h`, `coff/internal.h`, `coff/xcoff.h`, `libcoff.h`, `libxcoff.h`, and `xcofflink.h`.
- Uses many backend hooks/macros that abstract ABI details: `bfd_xcoff_swap_*`, `bfd_xcoff_ld*sz`, `bfd_xcoff_glink_code*`, `bfd_xcoff_stub_*`, `bfd_xcoff_function_descriptor_size`, `bfd_xcoff_create_csect_from_smclas`.
- Integrates with generic linker services such as `_bfd_generic_link_add_one_symbol`, `_bfd_generic_link_add_archive_symbols`, `bfd_coff_relocate_section`, string tables, archive traversal, and linker callbacks for diagnostics.

Integration role:
- Front half: reads input objects/shared objects and normalizes them into XCOFF linker state.
- Middle: sizes/allocates dynamic sections, computes exports/imports, performs GC, builds synthetic TOC/descriptors/glink/stubs.
- Back half: relocates input contents, emits XCOFF symbols/aux entries/line numbers/relocs, writes loader/debug/string tables, and flushes synthetic sections.
- This file is effectively the XCOFF-specific replacement for the generic ELF-style flow; `ld` drives it through BFD hooks and the callback bundle in `bfd_xcoff_link_params`.

Risks and sharp edges:
- Very stateful and order-sensitive. Many phases mutate the same symbol/section fields (`indx`, `ldsym`, `ldindx`, `toc_section`, `gc_mark`, `reloc_count`, `line_filepos`), so phase ordering is critical.
- Several unsupported or intentionally partial cases are called out with `FIXME`, `abort()`, `BFD_FAIL()`, or silent skips, especially around special reloc handling, script-generated section relocs, and some stub/descriptor cases.
- XCOFF semantics are unusual: symbols define csects, not just sections. The code repeatedly depends on symbol-class/aux-entry invariants and will hard-fail on malformed combinations.
- Memory ownership is subtle: section contents/relocs may be cached, freed, or reused depending on `keep_memory`; some functions free cached contents and then null out pointers manually.
- TOC range and branch-reach calculations are ABI-critical. Errors surface as TOC overflow, mis-sized TOC entries, or stub overcreation.
- Loader reloc policy depends on `textro`, section writability, and symbol resolution state; wrong classification would produce invalid runtime-loader data.
- Multiple-definition handling intentionally imitates AIX quirks rather than generic linker behavior, so the semantics are non-obvious.

Study notes:
- Read the pipeline in this order: `xcoff_link_add_symbols` -> `bfd_xcoff_size_dynamic_sections` -> `bfd_xcoff_build_dynamic_sections` -> `bfd_xcoff_size_stubs`/`bfd_xcoff_build_stubs` -> `_bfd_xcoff_bfd_final_link`.
- Key conceptual model: XCOFF linker symbols are the source of truth for csects, TOC entries, function descriptors, and loader records; normal COFF section boundaries are secondary.
- For dynamic linking, focus on `.loader` symbols/relocs rather than the ordinary symbol table.
- For call flow and range extension, trace `bfd_xcoff_type_of_stub`, `xcoff_stub_get_csect_in_range`, `xcoff_add_stub`, and `xcoff_stub_create_relocations`.
- For runtime import/export semantics, study `xcoff_mark_symbol`, `bfd_xcoff_import_symbol`, `bfd_xcoff_export_symbol`, `xcoff_auto_export_p`, and `xcoff_build_ldsym`.

## `sources/binutils-gdb/bfd/xcofflink.h`

Purpose: small public interface between `ld` and the XCOFF BFD backend. It exposes the control surface that the linker emulation layer uses to initialize XCOFF linking, size/build dynamic sections, manage imports/exports, and drive stub handling.

Important symbols and configuration:
- `struct bfd_xcoff_link_params` is the only visible config object here.
- Its fields define the stub integration contract:
  - `stub_bfd`: BFD that owns linker-generated stub sections.
  - `add_stub_section`: callback to create a stub section near a source section.
  - `layout_sections_again`: callback used when new stubs force another layout pass.
- Exported functions cover:
  - import/export and archive import-path handling: `bfd_xcoff_split_import_path`, `bfd_xcoff_set_archive_import_path`, `bfd_xcoff_import_symbol`, `bfd_xcoff_export_symbol`
  - linker bookkeeping: `bfd_xcoff_link_record_set`, `bfd_xcoff_link_count_reloc`, `bfd_xcoff_record_link_assignment`, `bfd_xcoff_link_init`
  - dynamic-section lifecycle: `bfd_xcoff_size_dynamic_sections`, `bfd_xcoff_build_dynamic_sections`, `bfd_xcoff_link_generate_rtinit`
  - stub lifecycle: `bfd_xcoff_size_stubs`, `bfd_xcoff_build_stubs`

Dependencies:
- Depends on BFD core types (`bfd`, `asection`, `bfd_link_info`, `bfd_link_hash_entry`, `bfd_size_type`, `bfd_vma`).
- Acts as the boundary between generic linker orchestration and the implementation in `xcofflink.c`.

Integration role:
- `ld` populates `bfd_xcoff_link_params`, calls `bfd_xcoff_link_init`, then uses the declared APIs at defined linker phases.
- Stub creation is explicitly cooperative: BFD decides when stubs are needed, but `ld` supplies placement and relayout callbacks.

Risks and study notes:
- The header is intentionally minimal; most behavior is encoded in call ordering and callback semantics rather than types.
- The three callback fields are high leverage: wrong `stub_bfd` ownership or relayout behavior would break stub addressability and final relocation layout.
- When studying integration, map each declaration here to its implementation in `xcofflink.c`; this header is the phase boundary, not the behavior definition.
