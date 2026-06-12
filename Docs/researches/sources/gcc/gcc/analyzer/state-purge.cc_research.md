# Research: sources/gcc/gcc/analyzer/state-purge.cc

## Purpose
`state-purge.cc` computes where analyzer state can be safely discarded at supergraph points to reduce `program_state` blowup. It performs separate reachability analyses for SSA names and local decls, tracks address-taken cases conservatively, and can annotate graph dumps with “needed here” versus “not needed here” information.

## Important APIs/Data Structures
- `get_candidate_for_purging(tree)` strips address/member/memory-reference wrappers and returns purge-eligible local decls while excluding globals.
- `gimple_op_visitor` walks load/store/address operations on superedges and populates decl-level need/address-taken worklists.
- `state_purge_map` owns per-SSA and per-decl analyses and coordinates construction, duplication updates, and destruction.
- `state_purge_per_ssa_name` stores `m_snodes_needing_name` and performs backward propagation from immediate uses to defs.
- `state_purge_per_decl` stores `m_snodes_needing_decl` plus `m_snodes_taking_address`, then performs both backward and forward graph traversals.
- Helpers `same_binding_p` and `fully_overwrites_p` decide whether a store kills the need to retain an older decl value.
- `state_purge_annotator` emits graphviz annotations summarizing needed and purgeable names per supernode.

## Control Flow
- `state_purge_map` constructor runs in three phases:
  - iterate all functions and SSA names, creating `state_purge_per_ssa_name` entries except virtual `.MEM` names;
  - walk all supergraph edges and inspect operations for local loads and address-taken uses, building decl worklists through `gimple_op_visitor`;
  - process each decl’s worklists to propagate necessity backward from uses and forward from address-taken points.
- `state_purge_per_ssa_name` starts from immediate uses, handles phi uses by selecting the relevant incoming superedge, and walks predecessors until a defining operation is found.
- `state_purge_per_decl::process_worklists` first walks backward from known uses until a full overwrite kills the prior value, then walks forward from address-taken points to conservatively retain state after aliases escape.
- `on_duplicated_node` on the map and both per-item analyses mirrors tracked “needed” membership onto duplicated supernodes.
- `state_purge_annotator::add_node_annotations` gathers same-function names into needed/not-needed vectors and prints them into graphviz rows.

## Dependencies
- Uses GCC SSA and GIMPLE iteration infrastructure, plus analyzer `supergraph`, `region-model`, `store`, and logging support.
- Depends on `region_model_manager` and `store_manager` to compare binding keys when deciding whether a statement fully overwrites a decl.
- Uses graphviz dump infrastructure via `dot_annotator` and `graphviz_out`.

## Integration Points
- The purge map is intended to drive state simplification elsewhere in the analyzer by answering whether a name/decl must still be kept at a supernode.
- Supergraph duplication support indicates this analysis feeds transformations that clone control-flow nodes after initial purge analysis.
- The graph annotator integrates with `-fdump-analyzer-state-purge` style output to make purge decisions inspectable.

## Risks
- Decl handling is deliberately conservative once addresses escape; forward propagation from `m_snodes_taking_address` can retain state long after the original value is provably dead.
- `fully_overwrites_p` relies on region/binding equivalence, so subtle layout or padding cases could affect precision.
- Skipping abnormal edges and debug stmts is necessary for supergraph consistency, but it means purge coverage follows supergraph modeling limitations.

## Test/Build Signals
- Guarded by `ENABLE_ANALYZER`.
- Timed with `TV_ANALYZER_STATE_PURGE`, signaling that compile-time cost is important enough to monitor.
- Extensive logger hooks and graph annotations provide built-in observability for debugging purge precision and performance.
