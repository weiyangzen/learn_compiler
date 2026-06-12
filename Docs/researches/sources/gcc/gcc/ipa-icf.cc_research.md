# Research: sources/gcc/gcc/ipa-icf.cc

## Purpose
`ipa-icf.cc` implements GCC's interprocedural identical code folding pass for functions and readonly variables. Its job is to discover symbols with identical semantics, refine candidate equivalence classes until remaining members are provably interchangeable, and then merge them by creating aliases, wrappers, call redirections, or body removals depending on visibility and target constraints.

## Important APIs/data structures
- Global pass state: `static sem_item_optimizer *optimizer`
  Shared across summary generation, summary read/write, and final execution.
- `symbol_compare_collection`
  Materializes per-symbol reference signatures used by `subdivide_classes_by_sensitive_refs`.
- `sem_item`
  Provides shared reference accounting, symbol-property comparison, hash strengthening via references, and alias-support checks.
- `sem_function`
  Implements:
  `get_hash` for CFG/GIMPLE fingerprints,
  `equals_wpa` for cheap cross-partition screening,
  `equals_private` for full GIMPLE/CFG equivalence,
  `merge` for alias/wrapper/redirection selection,
  `init` for deferred body parsing,
  `hash_stmt`, `compare_phi_node`, and `bb_dict_test` for structural comparison.
- `sem_variable`
  Implements initializer-tree equality, WPA-level metadata filtering, and alias-based variable merge.
- `sem_item_optimizer`
  Owns the full reduction pipeline and mutable work structures:
  `m_items`, `m_symtab_node_map`, `m_classes`, `worklist`, `m_references`, `m_removed_items_set`, and `m_merged_variables`.

## Control flow
Top-level pass flow is:
- `ipa_icf_generate_summary`
  Creates `optimizer`, registers symtab removal hooks, and parses candidate functions/variables.
- `ipa_icf_write_summary`
  Serializes per-symbol hashes plus function memory-access type metadata for LTO.
- `ipa_icf_read_summary`
  Recreates semantic items from LTO summary data and re-registers hooks.
- `ipa_icf_driver`
  Calls `optimizer->execute()`, deletes the optimizer, and returns `TODO_remove_functions` when merges occurred.

Within `sem_item_optimizer::execute`, the implemented pipeline is:
1. `filter_removed_items`
   Drops symbols deleted by hooks, aliases/body-removed items in LTO, non-readonly variables, or disabled variable ICF candidates.
2. `build_graph`
   Rebuilds `m_symtab_node_map`, forces local hashes in non-LTO mode, and records semantic-item references from direct callees plus IPA refs.
3. `update_hash_by_addr_refs`
   Extends hashes with address-sensitive refs, interposable/ref property bits, and selected polymorphic type identity.
4. `update_hash_by_memory_access_type`
   Adds alias-set fingerprints captured from memory accesses.
5. `build_hash_based_classes`
   Creates initial congruence classes by `(hash, item type)`.
6. `subdivide_classes_by_equality(true)`
   Uses `equals_wpa` to split hash buckets with only summary/WPA knowledge.
7. `process_cong_reduction`
   Runs graph-based refinement. It populates a Fibonacci-heap worklist from used classes, computes splitting bitmaps per reference index, replaces classes as needed, and finally splits again by sensitive reference signatures.
8. `parse_nonsingleton_classes`
   Fully initializes only items still in multi-member classes, which defers body loading and expensive work.
9. `subdivide_classes_by_equality(false)`
   Performs full equality on loaded bodies and constructors.
10. `process_cong_reduction` again
    Re-runs relational refinement after precise equality.
11. `merge_classes`
    Sorts deterministically by `DECL_UID`, chooses a source per class, respects `no_icf`, performs merges, and fixes points-to data for merged variables.

Function equality flow has two layers:
- `sem_function::equals_wpa`
  Rejects quickly on TU-retention flags, thunk state, personalities, optimization/target mismatches, result and parameter ABI mismatches, decl/type attributes, reference mismatches, and callgraph shape differences.
- `sem_function::equals_private`
  Requires matching CFG summary, builds a `func_checker`, compares arguments, labels, basic blocks, edges, and PHIs, and only then accepts semantic equality.

Variable equality flow is:
- `sem_variable::equals_wpa`
  Rejects on TU-retention, TLS, size/section/address-space/reference mismatches.
- `sem_variable::equals`
  Loads streamed constructors if needed, verifies type compatibility, then recursively compares initializer trees through `sem_variable::equals(tree, tree)`.

Merge flow is specialized by symbol kind:
- `sem_function::merge`
  Chooses among symbol alias creation, wrapper creation, caller redirection, or body removal. The decision depends on address significance, discardability, alias support, COMDAT boundaries, nested/static-chain constraints, stdarg, profitability, and noinline semantics.
- `sem_variable::merge`
  Only creates aliases and rejects more aggressively for constant-pool, discardable, alignment-sensitive, or COMDAT-incompatible cases.

## Dependencies
- GCC IPA/callgraph infrastructure: `cgraph`, `varpool`, `symtab`, `ipa_ref`, alias handling, thunk handling
- GIMPLE structural comparison helpers from `ipa-icf-gimple.h`
- Hashing and bitmap infrastructure: `inchash`, `hash_map`, `hash_table`, `bitmap`, `bitmap_obstack`, `fibonacci_heap`
- IPA summaries and utilities: `ipa-fnsummary`, `ipa-cp`, `ipa-prop`, points-to data, `coverage_compute_cfg_checksum`
- LTO streaming support for summary serialization/deserialization
- Target and ABI facilities: function target options, optimization options, alias support macros, sanitizer alignment constraints

## Integration points
- Symtab hooks: `register_hooks`, `unregister_hooks`, `cgraph_removal_hook`, `varpool_removal_hook`
  The pass integrates with global symbol deletion and must stay coherent while other IPA passes mutate the graph.
- LTO/WPA: `write_summary`, `read_section`, `read_summary`
  The pass can operate in summary-driven mode before full bodies are loaded.
- Callgraph and varpool mutation:
  `redirect_all_callers`, `cgraph_node::create_alias`, `varpool_node::create_alias`, `create_wrapper`, body release/reset, profile merging.
- Points-to repair:
  `fixup_points_to_sets` and `set_alias_uids` patch alias-analysis state after variable folding.
- Pass manager:
  `pass_ipa_icf` exposes gate/execute hooks and returns `TODO_remove_functions` so downstream cleanup can remove dead nodes.

## Risks
- Semantic correctness is spread across hashing, WPA filters, full equality, and congruence reduction. A bug in any stage can create false positives that miscompile.
- `sem_function::merge` is particularly delicate because it mutates aliases, COMDAT membership, wrappers, caller edges, profile data, and merged-comdat flags in one routine.
- Reference-sensitive behavior depends on symbol-property comparisons such as inline flags, virtual-table semantics, final flags, section/attribute compatibility, and interposability. Missing one of these would allow unsound merges.
- The variable tree comparator intentionally punts on some declaration forms like `CONST_DECL`, `FIELD_DECL`, and `LABEL_DECL`; extending it incorrectly could bypass the separate IPA-ref reasoning it relies on.
- Points-to fixup is explicitly partial in comments. Changes here risk latent alias-analysis inconsistencies even when the merge itself succeeds.

## Test/build signals
- The file is instrumented heavily for dumps and assertions: `dump_file`, `TDF_DETAILS`, `flag_checking`, `gcc_assert`, and `gcc_checking_assert`.
- Deterministic sorting in `merge_classes` is called out as required for `-fcompare-debug`, which is a concrete regression signal for any change affecting ordering.
- The pass emits detailed optimization/missed-optimization messages, so dump diffing is likely a practical validation path.
- LTO summary code, `in_lto_p` branches, and WPA-vs-full-equality staging indicate that both regular and LTO pipelines are essential validation targets.
