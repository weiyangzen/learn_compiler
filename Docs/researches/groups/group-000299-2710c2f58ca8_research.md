## `sources/binutils-gdb/gdb/dwarf2/loc.c`
- Purpose: core DWARF location-expression and location-list engine for GDB. It decodes `.debug_loc`, `.debug_loclists`, and `.debug_loc.dwo`, evaluates DWARF expressions into `value *`, resolves frame bases, entry values, tail-call call-site metadata, dynamic properties, human-readable descriptions, and tracepoint/agent-expression compilations.
- Important symbols/configuration: `debug_loc_kind`; `decode_debug_loc_addresses`, `decode_debug_loclists_addresses`, `decode_debug_loc_dwo_addresses`; `dwarf2_find_location_expression`; `dwarf2_evaluate_loc_desc[_full]`; `dwarf2_evaluate_property`; `call_site_target::iterate_over_addresses`; tail-call helpers `func_verify_no_selftailcall`, `call_site_find_chain`; `dwarf2_get_symbol_read_needs`; AX compiler `dwarf2_compile_expr_to_ax`; exported ops tables `dwarf2_locexpr_funcs`, `dwarf2_loclist_funcs`, `dwarf2_block_frame_base_*_funcs`. Runtime toggles: `entry_values_debug`, `dwarf_always_disassemble`.
- Dependencies: tightly coupled to `dwarf2/expr.h` evaluation (`dwarf_expr_context`), CU/objfile abstractions, frame/regcache/value APIs, symbol/block lookup, call-site metadata, compile support (`compile_dwarf_*_to_c`), frame-base/CFA helpers, agent-expression opcodes, and DWARF LEB/integer extractors.
- Integration role: this is the bridge from raw DWARF bytecode to almost every “where is the variable / what was its entry value / how do I compile this for tracing” query. It also plugs into symbol resolution through `symbol_computed_ops` and function block frame-base callbacks.
- Risks: malformed bytecode handling is complex and version-sensitive; unsupported opcodes in AX translation cause hard errors; entry-value logic depends on reliable call-site/tail-call metadata and matching caller/callee architectures; self-tail-call detection is conservative but expensive; relocation/base-address rules differ across DWARF versions and DWO vs non-DWO.
- Study notes: follow the pipeline in this order: loclist decoding -> `dwarf2_find_location_expression` -> `dwarf2_evaluate_loc_desc_full`; then separately read the call-site/entry-value path and the AX compilation path. The selftest only exercises a CFG corner case in `dwarf2_get_symbol_read_needs`, so most behavior is unittested elsewhere or only by integration.

## `sources/binutils-gdb/gdb/dwarf2/loc.h`
- Purpose: private DWARF location API shared inside the DWARF reader, declaring baton layouts, evaluation helpers, frame-base lookup, synthetic-pointer support, call-site chain lookup, and compiler/property helpers.
- Important symbols/configuration: `dwarf2_locexpr_baton`, `dwarf2_field_location_baton`, `dwarf2_loclist_baton`, `dwarf2_property_baton`, `property_addr_info`, `call_site_chain`; exported globals `entry_values_debug`; exported ops tables `dwarf2_locexpr_funcs`, `dwarf2_loclist_funcs`, `dwarf2_block_frame_base_*_funcs`.
- Dependencies: includes `gdbtypes.h`, `dwarf2/attribute.h`, `dwarf2/expr.h`; types here are consumed by DWARF readers, symbol machinery, and dynamic-property resolution.
- Integration role: defines the ABI between DWARF DIE decoding and later symbol evaluation. Batons are stored as `SYMBOL_LOCATION_BATON` payloads for computed symbols.
- Risks: baton fields are raw pointers into section buffers, so lifetime assumptions are critical; the union in `dwarf2_property_baton` depends on caller knowing the property kind; conditional `DWARF_FORMAT_AVAILABLE` changes functionality at compile time.
- Study notes: map each struct here to the implementation in `loc.c`; `is_reference` and `is_field_location` are especially important semantic flags.

## `sources/binutils-gdb/gdb/dwarf2/macro.c`
- Purpose: parses DWARF macro sections (`.debug_macinfo`, `.debug_macro`, GNU variants, DWZ/supplementary forms) and populates GDB’s macro tables for a compilation unit.
- Important symbols/configuration: `macro_start_file`, `parse_macro_definition`, `skip_form_bytes`, `skip_unknown_opcode`, `dwarf_parse_macro_header`, `dwarf_decode_macro_bytes`, `dwarf_decode_macros`. Handles direct strings, `strp`, `strx`, supplementary strings, imports, vendor opcodes, and the two-pass “find main file first, then decode” workflow.
- Dependencies: depends on DWARF section readers, LEB/string readers, line table file-name resolution, `buildsym_compunit`, `macrotab`, DWZ string access, and complaint/reporting utilities.
- Integration role: converts macro debug records into `macro_table` state attached to the compilation unit builder, preserving include nesting and command-line vs source-file definitions.
- Risks: tolerant-but-complex malformed-input handling; recursive `DW_MACRO_import` must be cycle-broken with `include_hash`; correctness depends on line-header file numbering; section flavor differences and form skipping logic are easy places for silent desync after corruption.
- Study notes: the first-pass/second-pass structure matters: first it identifies the base source file so command-line macros can be attached correctly, then it performs real decoding. Clang/GCC quirks are explicitly encoded in complaints and workarounds.

## `sources/binutils-gdb/gdb/dwarf2/macro.h`
- Purpose: minimal public declaration for DWARF macro decoding entrypoint.
- Important symbols/configuration: `dwarf_decode_macros(...)` with inputs for macro section, line header, string sections, `str_offsets_base`, GNU-mode flag, and owning CU.
- Dependencies: forward-declares only the types needed by callers, notably `dwarf2_per_objfile`, `buildsym_compunit`, `dwarf2_section_info`, `line_header`, `dwarf2_cu`.
- Integration role: used by DWARF reading code to hand a macro section plus supporting string tables into `macro.c`.
- Risks: signature is large and configuration-heavy; caller must pass matching sections/bases for `strx` and supplementary forms.
- Study notes: use this header together with `macro.c`; almost all semantics live in the implementation.

## `sources/binutils-gdb/gdb/dwarf2/mapped-index.h`
- Purpose: abstract base for “mapped index” readers used by GDB quick-symbol infrastructure.
- Important symbols/configuration: `dwarf_scanner_base` virtual interface: `start_reading`, `make_quick_functions`, `version_check`, `index_for_writing`, `wait_completely`, `lookup`.
- Dependencies: depends on `quick-symbol.h`; forward-declares `cooked_index` and `dwarf2_per_cu`.
- Integration role: normalizes access to different index backends (`.gdb_index`, `.debug_names`, cooked index), so per-BFD code can own one scanner polymorphically.
- Risks: intentionally weak default implementations mean subclasses must override correctly or features silently degrade; `index_for_writing` is a behavioral contract, not enforced by type system.
- Study notes: this file is architectural glue. Read it before `read-debug-names.c` and `read-gdb-index.c` to understand why both instantiate different index subclasses.

## `sources/binutils-gdb/gdb/dwarf2/parent-map.c`
- Purpose: debug/dump support for parent-map structures that associate DIE address ranges with containing cooked-index entries.
- Important symbols/configuration: `dump_parent_map`, `parent_map::dump`, `parent_map_map::dump`.
- Dependencies: uses `addrmap_dump`, `cooked_index_entry`, DWARF section buffers from `dwarf2_per_bfd`, and `ui_file` logging.
- Integration role: purely introspection-oriented; helps inspect the deferred parent-context mapping used by cooked-index construction.
- Risks: address-to-section annotation is best-effort and depends on buffer range membership; dump output is diagnostic only.
- Study notes: small companion to `parent-map.h`; value lies in understanding how stored raw addresses are rendered back into “section + offset -> parent DIE name”.

## `sources/binutils-gdb/gdb/dwarf2/parent-map.h`
- Purpose: defines immutable/mutable maps from DIE byte ranges to parent `cooked_index_entry` objects, used to recover containing scopes for deferred DIEs.
- Important symbols/configuration: `parent_map`, `parent_map::addr_type`, `form_addr`, `add_entry`, `find`, `to_fixed`; `parent_map_map` for owning many fixed maps and supporting thread-safe lookup.
- Dependencies: built on `addrmap_mutable`/`addrmap_fixed`, obstacks, and `cooked_index_entry`.
- Integration role: supports cooked-index name reconstruction when definitions/specifications appear outside lexical parent scope in raw DWARF. `parent_map_map` converts mutable maps into fixed maps because splay-tree-based mutable maps are not safe for concurrent reads.
- Risks: uses pointer-as-address encoding for DIE locations (`form_addr`), so validity depends on stable section-buffer addresses; incorrect range coverage would mis-parent symbols and therefore corrupt qualified-name reconstruction.
- Study notes: the comment’s `X::method` example is the design motivation. The fixed-map conversion is the concurrency-critical detail.

## `sources/binutils-gdb/gdb/dwarf2/public.h`
- Purpose: small public API surface for initializing GDB DWARF reading and frame info.
- Important symbols/configuration: `enum class dw_index_kind { GDB_INDEX, DEBUG_NAMES }`; `dwarf2_initialize_objfile`, `dwarf2_build_frame_info`, `dwarf2_append_unwinders`. Compile-time fallback stubs exist when `DWARF_FORMAT_AVAILABLE` is off.
- Dependencies: callers need `objfile`, `gdbarch`, and optional `dwarf2_debug_sections`.
- Integration role: entrypoint from the rest of GDB into DWARF setup, index detection, and frame unwinder registration.
- Risks: compile-time feature gating changes behavior from functional to warning-only stubs; callers must tolerate false/no-op results.
- Study notes: this is the externally visible façade; details live in the reader/frame implementation elsewhere.

## `sources/binutils-gdb/gdb/dwarf2/read-debug-names.c`
- Purpose: ingests DWARF-5 `.debug_names` into GDB’s cooked index format, including CU/TU validation, foreign type-unit placeholders, parent resolution, addrmap installation from `.debug_aranges`, and background finalization.
- Important symbols/configuration: `dwarf2_debug_names_index`, `debug_names_index`, `mapped_debug_names_reader`; scan pipeline `scan_one_entry`, `scan_entries`, `scan_all_names`; validators `build_and_check_cu_list_from_debug_names`, `build_and_check_tu_list_from_debug_names`, `create_foreign_type_units_from_debug_names`; parser `read_debug_names_from_section`; top-level `dwarf2_read_debug_names`.
- Dependencies: uses cooked-index worker/shard machinery, DWARF unit lookup, `.debug_aranges`, DWZ support, thread pool, abbreviation/form decoding, language mapping, and `read_indirect_string_at_offset`.
- Integration role: one of GDB’s “quick symbol” backends. It converts an on-disk names index into cooked-index shards and then hands them to `per_bfd->start_reading`.
- Risks: only accepts GDB-produced augmentation strings (`GDB2`/`GDB3`); rejects generic producer `.debug_names`; parent resolution semantics differ between augmentations; CU/TU tables must exactly match already discovered units; bad forms or entry-pool references produce complaints and partial loss.
- Study notes: the core data model is “name table entry -> one or more cooked_index_entry objects”. `GDB2` parent resolution is heuristic by language/name-table slot; `GDB3` is cleaner because parent is an entry-pool offset.

## `sources/binutils-gdb/gdb/dwarf2/read-debug-names.h`
- Purpose: declarations/constants for the `.debug_names` reader.
- Important symbols/configuration: augmentation constants `dwarf5_augmentation_1/2/3`; `dwarf2_read_debug_names`.
- Dependencies: only forward-declares `dwarf2_per_objfile`; relies on `gdb_byte`, `ULONGEST`.
- Integration role: shared contract between DWARF initialization code and the `.debug_names` implementation.
- Risks: augmentation constants encode on-disk compatibility policy; changing them would affect interoperability with indices GDB writes/accepts.
- Study notes: `GDB3` differs from `GDB2` only in `DW_IDX_parent` interpretation.

## `sources/binutils-gdb/gdb/dwarf2/read-gdb-index.c`
- Purpose: reads legacy/current `.gdb_index` into cooked-index structures, builds CU/TU/unit tables, reconstructs symbol entries, creates address maps, extracts “main” shortcut metadata, and starts async index finalization.
- Important symbols/configuration: `use_deprecated_index_sections`; classes `dwarf2_gdb_index`, `cooked_gdb_index`, `offset_view`, `mapped_gdb_index`, `gdb_index_worker`; parsers/helpers `read_gdb_index_from_buffer`, `create_cus_from_gdb_index`, `create_signatured_type_table_from_gdb_index`, `create_addrmap_from_gdb_index`, `mapped_gdb_index::build_name_components`, `set_main_name`; top-level `dwarf2_read_gdb_index`.
- Dependencies: depends on index-common macros (`GDB_INDEX_*` extractors), DWZ, cooked index, unit allocation/finalization, CP name splitting, address maps, complaint/warning infrastructure, and CLI set/show registration.
- Integration role: alternative quick-symbol backend to `.debug_names`; converts a packed `.gdb_index` constant-pool/symbol-table format into cooked-index entries searched by normal quick-symbol code.
- Risks: version-sensitive parsing (`7..9` accepted); name-component reconstruction is heuristic and language-dependent, especially for Ada/C++; address ranges must be non-overlapping and section-contained or the entire index is rejected; older gold/gdb producer quirks are partially tolerated.
- Study notes: unlike `.debug_names`, this format stores less semantic detail, so `build_name_components` synthesizes hierarchy from symbol names. The `shortcut_table` is a version-9 optimization solely for recognizing `main`.

## `sources/binutils-gdb/gdb/dwarf2/read-gdb-index.h`
- Purpose: declarations and small constants for `.gdb_index` ingestion.
- Important symbols/configuration: pseudo-tags `DW_TAG_GDB_INDEX_OTHER`, `DW_TAG_GDB_INDEX_TYPE`; callback typedefs `get_gdb_index_contents_ftype`, `get_gdb_index_contents_dwz_ftype`; `dwarf2_read_gdb_index`.
- Dependencies: uses `gdbsupport/function-view.h`; forward-declares `dwarf2_per_bfd`, `dwarf2_per_objfile`, `dwz_file`, `objfile`.
- Integration role: abstracts how the caller supplies raw `.gdb_index` bytes from main objfile and DWZ file, while exposing the single reader entrypoint.
- Risks: pseudo-tags are internal protocol between this reader and cooked-index matching logic; misuse outside this path would blur domain distinctions.
- Study notes: these constants exist because `.gdb_index` collapses symbol categories more aggressively than full DWARF, so the reader must reintroduce enough structure for GDB lookup semantics.
