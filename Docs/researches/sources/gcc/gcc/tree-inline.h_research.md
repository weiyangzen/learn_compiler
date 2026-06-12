# Research: sources/gcc/gcc/tree-inline.h

## Purpose
This header defines GCC's tree-level inlining and body-duplication interface. It exposes the shared state object, policy enums, cost-model structures, and public entry points used by the GIMPLE/tree inliner, cloning/versioning logic, and clients that need to duplicate declarations, types, functions, or statement sequences.

## Important APIs/Data Structures
- `enum copy_body_cge_which`
  Selects how callgraph edges are handled during duplication: duplicate them for inlining/cloning, move them for versioning/parallelization, or move clone edges for saved clones.
- `struct copy_body_data`
  Central context passed through tree and GIMPLE remapping. Key fields include:
  - source/destination functions and cgraph nodes: `src_fn`, `dst_fn`, `src_node`, `dst_node`, `src_cfun`
  - remapping state: `decl_map`, `debug_map`, `dependence_map`, `eh_map`
  - duplication policy hooks: `copy_decl`, `transform_call_graph_edges`, `transform_new_cfg`, `transform_return_to_modify`, `transform_parameter`
  - side-channel state: `retvar`, `call_stmt`, `entry_bb`, `blocks_to_copy`, `debug_stmts`, `statements_to_fold`, `param_body_adjs`, `killed_new_ssa_names`
  The structure shows that this subsystem is not just a tree copier; it coordinates CFG, EH, SSA/debug state, callgraph maintenance, OpenMP/SIMT bookkeeping, and IPA-driven parameter rewriting.
- `struct eni_weights`
  Cost weights used by instruction-estimation heuristics. Fields such as `call_cost`, `indirect_call_cost`, `div_mod_cost`, `omp_cost`, `tm_cost`, `return_cost`, and `time_based` drive size/time estimates used by inlining heuristics.
- Public globals:
  - `eni_inlining_weights`
  - `eni_size_weights`
  - `eni_time_weights`
- Public entry points:
  - initialization and legality: `init_inline_once`, `tree_inlinable_function_p`, `tree_versionable_function_p`, `copy_forbidden`
  - duplication/remapping: `copy_tree_body_r`, `copy_tree_r`, `insert_decl_map`, `remap_decl`, `remap_type`, `copy_decl_no_change`, `copy_decl_for_dup_finish`, `copy_decl_to_var`, `build_duplicate_type`
  - inlining/versioning helpers: `optimize_inline_calls`, `maybe_inline_call_in_expr`, `copy_gimple_seq_and_replace_locals`, `copy_fn`
  - heuristics/utilities: `estimate_move_cost`, `estimate_num_insns`, `estimate_num_insns_fn`, `estimate_num_insns_seq`, `force_value_to_type`

## Control Flow
The header implies a two-level control flow. Front-end or IPA callers first ask whether a function is copyable/inlinable through `copy_forbidden`, `tree_inlinable_function_p`, or `tree_versionable_function_p`. Once duplication is allowed, callers populate a `copy_body_data` instance describing source/destination functions, remapping tables, and policy flags. Tree/GIMPLE walkers then use that state through callbacks like `copy_tree_body_r`, `remap_decl`, and `remap_type`, while higher-level entry points such as `optimize_inline_calls`, `copy_gimple_seq_and_replace_locals`, and `copy_fn` orchestrate whole-body or whole-sequence duplication.

## Dependencies
The header depends on GCC middle-end core types that are intentionally forward-declared or included transitively elsewhere:
- `tree`, `gimple`, `gcall`, `gdebug`, `gimple_seq`, `basic_block`
- cgraph structures such as `cgraph_node` and `cgraph_edge`
- GCC containers such as `hash_map`, `hash_set`, `vec`, and `bitmap`
- IPA adjustment machinery via `ipa_param_body_adjustments`
This makes the header a shared contract between the tree inliner, SSA/CFG code, callgraph management, EH remapping, and IPA clone/versioning passes.

## Integration Points
- Included by the implementation file `tree-inline.cc`, but also intended for other middle-end users that need tree/body duplication services.
- Connects directly to callgraph/cgraph code through edge-handling policy in `copy_body_cge_which` and node fields in `copy_body_data`.
- Connects to IPA parameter rewriting through `param_body_adjs`.
- Connects to debug and dependence metadata handling through `debug_map`, `debug_stmts`, `dependence_map`, and `killed_new_ssa_names`.
- Connects to GCC inlining heuristics through the exported `eni_*_weights` state and `estimate_num_insns*` APIs.

## Risks
- `copy_body_data` is a large mutable context with many optional fields and mode flags, so incorrect initialization can produce subtle SSA, EH, debug, or callgraph corruption.
- The exported walkers and remappers are low-level and policy-driven; callers must keep `transform_*` flags consistent with the intended operation or they can mix inlining, cloning, and versioning semantics incorrectly.
- Debug, dependence-clique, and OpenMP/SIMT support are embedded in the same contract as basic duplication, increasing coupling and making partial reuse error-prone.
- The global `eni_*_weights` variables expose heuristic tuning as mutable process-wide state, which is efficient but makes behavior sensitive to initialization order.

## Test/Build Signals
- The declarations are central enough that any GCC build involving the tree inliner, IPA cloning/versioning, or constexpr-style body copying will compile against this header.
- The API surface includes explicit verification-oriented hooks such as `tree_inlinable_function_p`, `copy_forbidden`, and cost estimators, indicating this interface feeds both legality checks and heuristics.
- The presence of debug-, SSA-, and EH-specific fields in `copy_body_data` is a signal that correctness is validated indirectly by GCC checking builds, CFG/SSA verification passes, and debug-info-sensitive tests rather than by standalone unit tests in this header.
