# Research: sources/gcc/gcc/lto/lto-common.cc

## Purpose
`lto-common.cc` is the core reader/merger for GCC LTO object contents. It owns object-section discovery helpers, canonical type hashing and merging, streamed tree SCC deduplication, declaration-resolution bookkeeping, per-file section loading, symbol table ingestion, declaration fixups, and the top-level `read_cgraph_and_symbols` pipeline used by both normal LTO and `lto-dump`.

## Important APIs/data structures
- Section and file helpers:
  - `lto_obj_create_section_hash_table` builds the name-keyed table of `lto_section_slot` entries used when indexing object sections.
  - `lto_file_read`, `lto_read_section_data`, `get_section_data`, and `free_section_data` are the main object-section readers.
  - `lto_create_files_from_ids`, `lto_file_finalize`, and `lto_flatten_files` convert an object with subfiles/IDs into normalized `lto_file_decl_data` arrays.
- Type-merging machinery:
  - `gimple_canonical_types`, `canonical_type_hash_cache`, and `types_to_register` track cross-TU type canonicalization state.
  - `hash_canonical_type`, `iterative_hash_canonical_type`, `gimple_register_canonical_type`, and `lto_register_canonical_types_for_odr_types` compute and install canonical types, including ODR-aware handling.
- Tree SCC merging:
  - `struct tree_scc` plus `tree_scc_hash` represent mergeable strongly connected components of streamed trees.
  - `compare_tree_sccs_1`, `compare_tree_sccs`, `process_dref`, `unify_scc`, and `process_new_tree` are the deduplication path for structurally equal streamed trees.
- Decl/state handling:
  - `lto_read_in_decl_state` decodes a streamed `lto_in_decl_state`.
  - `get_resolution`, `register_resolution`, `lto_register_var_decl_in_symtab`, and `lto_register_function_decl_in_symtab` tie streamed declarations to linker-plugin resolution state.
  - `lto_fixup_prevailing_type`, `lto_fixup_prevailing_decls`, `lto_fixup_state`, and `lto_fixup_decls` rewrite references toward prevailing declarations after symbol merge decisions.
- Top-level entrypoints:
  - `read_cgraph_and_symbols`
  - `print_lto_report_1`
  - `lto_eh_personality`
  - `lto_fe_init`
- Global state exported through the header:
  - `first_personality_decl`
  - `lto_eh_personality_decl`
  - `tree_with_vars`

## Control flow
`lto_fe_init` prepares the LTO reader frontend: process title, streamer hooks, input hooks, statistics reset, bitmap obstack, and GIMPLE CFG hooks. `read_cgraph_and_symbols` then becomes the main load pipeline. It initializes the symbol table, optional resolution-file handling, canonical-type caches, and SCC hash state. Before reading any input files, it pre-registers common global types so alias-set sharing is stable across languages and translation units.

For each input filename, `read_cgraph_and_symbols` opens the object with `lto_obj_file_open`, calls `lto_file_read`, and accumulates `lto_file_decl_data`. `lto_file_read` itself reads resolution state, indexes sections, materializes subfiles by ID, decodes declaration streams via `lto_read_decls`, and prepares deferred section access through hooks. Once all files are loaded, `lto_flatten_files` normalizes subfiles into one `all_file_decl_data` array, and `lto_register_canonical_types_for_odr_types` finishes delayed ODR-type canonicalization.

The next phase reads the symbol table with `input_symtab`, imports offload tables, and copies resolution data from per-file maps into symtab nodes. In non-LTRANS mode the code merges declarations (`lto_symtab_merge_decls`), then walks every stored declaration stream and every tree recorded in `tree_with_vars` to replace stale declarations with prevailing ones. It next reads top-level asm blocks and IPA summaries.

For full LTO/WPA, a later symbol-merge phase runs `lto_symtab_merge_symbols`, analyzes top-level asm, removes unreachable nodes, and marks the symtab ready for IPA. For LTRANS, it still prunes unreachable nodes in the already-partitioned symtab. Throughout this process, on-demand section readers (`get_section_data`) allow later passes to fetch raw section payloads by name without the original file reader keeping every section resident.

The file’s internal tree-merge logic is especially central. Streamed trees are compared structurally, but with deliberate exclusions for fields rebuilt later (`TYPE_NEXT_VARIANT`, pointer/reference chains, locations) or that must not drive merging (`TYPE_ALIAS_SET`). SCC-based comparison lets cyclic tree graphs merge as a unit rather than node-by-node, which is necessary for mutually recursive type graphs and complex declaration/type webs.

## Dependencies
- Heavy GCC middle-end/tree infrastructure: `tree.h`, `gimple.h`, `tree-streamer.h`, `cgraph.h`, `lto.h`, `lto-symtab.h`, `ipa-*`, `symbol-summary.h`, `tree-pretty-print.h`, `print-tree.h`, and more.
- Object and section helpers from `lto-object.cc` via `lto_obj_file_open` / `lto_obj_file_close`.
- `common.h` and `lto-common.h` for shared declarations.
- Splay trees, hash tables, obstacks, and GGC-managed vectors are used throughout to store per-file and per-tree state.

## Integration points
- `lto-dump.cc` reuses `lto_fe_init` and `read_cgraph_and_symbols` to load objects without performing a full code-generation flow.
- The rest of the LTO pipeline consumes the hooks installed by `lto_set_in_hooks`, so passes can lazily read section contents from `lto_file_decl_data`.
- Linker-plugin resolution files integrate here through `resolution_file_name` and per-symbol `ld_plugin_symbol_resolution`.
- EH personality selection bridges frontend-independent LTO state (`first_personality_decl`) with backend personality generation (`lhd_gcc_personality`).

## Risks
- This file holds a large amount of subtle invariants around tree identity, canonical types, and declaration replacement. Small changes can create mismerges that only appear on specific language mixes or recursive type graphs.
- Several routines intentionally skip comparing or streaming selected fields and then reconstruct them later. If any omitted field becomes semantically important, silent miscompares are possible.
- Resolution handling assumes the linker plugin reports symbol status consistently. Missing resolution data for emitted symbols is treated as fatal.
- The SCC merge path is correctness-sensitive and performance-sensitive. Pathological hash collisions or an incomplete structural comparison can produce quadratic behavior or incorrect sharing.
- Memory-management mode is mixed: GGC, manual `new/delete`, obstacks, and plain `malloc/free` coexist. Phase-boundary cleanup must remain aligned with later lazy section readers.

## Test/build signals
- `print_lto_report_1` exposes internal statistics for tree reads, SCC merges, canonical type tables, collisions, and prevailing types. These counters are explicit observability hooks for LTO behavior.
- Numerous `gcc_assert` / `gcc_checking_assert` checks defend invariants around type streaming, SCC comparison, resolution sizes, and file flattening.
- User-facing progress messages such as “Reading object files”, “Reading the symbol table”, “Merging declarations”, and “Reading summaries” delineate phase boundaries.
- Fatal diagnostics for missing resolution data, broken object reads, and merge errors are the primary runtime signal that this loader/merger sits on the correctness-critical path.
