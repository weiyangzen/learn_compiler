# Research: sources/gcc/gcc/ipa-icf.h

## Purpose
`ipa-icf.h` declares the core data model for GCC's interprocedural identical code folding pass. It defines the semantic item abstractions that represent candidate functions and readonly variables, the congruence-class machinery used to group potentially equivalent symbols, and the optimizer object that orchestrates hash partitioning, equality refinement, graph-based splitting, summary I/O, and final merges.

## Important APIs/data structures
- `ipa_icf::congruence_class`
  Holds a mutable equivalence class of `sem_item *` members, tracks whether it is queued in the reduction worklist, carries a stable class id, and accumulates `referenced_by_count` for priority ordering.
- `sem_item_type`
  Distinguishes function items (`FUNC`) from variable items (`VAR`), which is important because the pass never merges across those kinds.
- `symbol_compare_collection` and `symbol_compare_hash`
  Canonicalize a symbol's address-sensitive references and interposable references so classes can later be subdivided when reference shape differs even if earlier hashes matched.
- `sem_usage_pair`, `sem_usage_hash`, `ref_map`
  Encode "target item + reference index" keys and map them to callers/users. This is the lookup structure used by congruence reduction to discover which classes a given reference position can split.
- `sem_item`
  Abstract base for semantic entities. Important state includes:
  `node`, `decl`, `reference_count`, `cls`, `index_in_class`, `usage_index_bitmap`, `refs_set`, `global_hash`, `referenced_by_count`, cached `m_hash`, and `m_hash_set`.
  Core APIs:
  `init`, `equals_wpa`, `equals`, `get_hash`, `merge`, `dump_to_file`, `add_reference`, `update_hash_by_addr_refs`, `update_hash_by_local_refs`, and symbol-reference comparison helpers.
- `sem_function`
  Function-specific semantic item. It stores CFG and GIMPLE fingerprints such as `arg_count`, `edge_count`, `bb_sizes`, `cfg_checksum`, `gcode_hash`, `memory_access_types`, `ssa_names_size`, `bb_sorted`, and `m_alias_sets_hash`. Its API adds `parse`, `hash_stmt`, `compare_polymorphic_p`, `compatible_parm_types_p`, `param_used_p`, and private structural comparators for BBs, PHIs, and edges.
- `sem_variable`
  Variable-specific semantic item. It contributes `parse`, tree-initializer equality, and variable alias creation during merge.
- `congruence_class_group` and `congruence_class_hash`
  Bucket congruence classes by `(hash, type)`, allowing multiple refined classes to coexist under the same original hash.
- `sem_item_optimizer`
  The top-level pass object. Major members:
  `worklist`, `m_items`, `m_removed_items_set`, `m_classes`, `m_classes_count`, `m_symtab_node_map`, `m_bmstack`, `m_merged_variables`, and `m_references`.
  Major APIs:
  `parse_funcs_and_vars`, `execute`, `write_summary`, `read_summary`, hook registration/removal, class construction, graph construction, equality subdivision, congruence reduction, merge, and points-to fixups.

## Control flow
The header sketches a two-phase algorithm.

First, `sem_item_optimizer::parse_funcs_and_vars` creates `sem_function` and `sem_variable` objects for candidate symbols and records them in `m_symtab_node_map`.

Second, `execute` drives the reduction pipeline:
- build graph edges among semantic items with `build_graph`
- strengthen item hashes with reference-sensitive updates
- build initial classes with `build_hash_based_classes`
- split classes with `subdivide_classes_by_equality`
- run iterative congruence reduction using `worklist_push`, `worklist_pop`, `do_congruence_step`, and `do_congruence_step_for_index`
- split further by address/interposable reference shape
- merge remaining equal items with `merge_classes`
- repair points-to information for merged variables

LTO/WPA support is explicit in the interface: `write_summary`, `read_summary`, and `read_section` let the pass serialize hashes and selected function metadata instead of always requiring full bodies.

## Dependencies
- GCC IPA graph types: `symtab_node`, `cgraph_node`, `varpool_node`, `cgraph_edge`
- GCC tree/GIMPLE support through declarations used by `func_checker`, `tree`, `gimple`, and EH region metadata
- GCC containers and allocators: `vec`, `auto_vec`, `hash_map`, `hash_set`, `bitmap`, `bitmap_obstack`, `fibonacci_heap`
- LTO summary I/O types such as `lto_file_decl_data`
- `ipa_icf_gimple::func_checker` and `ipa_icf_gimple::sem_bb` from the companion GIMPLE-comparison layer

## Integration points
- Symtab removal hooks are first-class API in `sem_item_optimizer`, showing the pass expects concurrent symbol deletion by other IPA steps and must filter stale items.
- `merge` on both `sem_function` and `sem_variable` is the bridge from analysis to actual callgraph/varpool mutation.
- `fixup_points_to_sets` indicates the pass does not operate in isolation; variable merging feeds back into later alias analysis consumers.
- The LTO summary methods integrate the pass with WPA/LTRANS partitioning, allowing precomputed hashes to flow between compilation stages.

## Risks
- The abstraction is stateful and mutation-heavy. Incorrect maintenance of `cls`, `index_in_class`, or `usage_index_bitmap` would corrupt later splitting logic.
- Hash-driven grouping is only safe because it is followed by equality and congruence refinement. Any future shortcut that treats hash equality as semantic equality would be unsound.
- `sem_item` mixes analysis state, merge state, and serialization state; lifecycle mistakes around `m_hash_set`, `refs_set`, or deferred `init` could be subtle.
- The optimizer owns raw pointers in several vectors/maps, so hook-triggered removal and class rebuilding rely on careful sequencing to avoid stale references.

## Test/build signals
- The interface exposes explicit debug and verification hooks: `dump`, `dump_to_file`, `checking_verify_classes`, and `verify_classes`.
- `flag_checking` support is assumed by the API shape, meaning debug builds are expected to assert class consistency aggressively.
- Presence of WPA summary read/write APIs is a strong signal that both non-LTO and LTO builds are intended execution modes and should be covered when validating changes.
