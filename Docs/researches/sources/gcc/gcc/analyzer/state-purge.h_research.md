# Research: sources/gcc/gcc/analyzer/state-purge.h

## Purpose
`state-purge.h` declares the data structures used to precompute where checker and symbolic state can be purged from analyzer `program_state` objects. The goal is to curb state explosion by retaining SSA-name and decl state only at supernodes that still need it.

## Important APIs/Data Structures
- `state_purge_map` is the top-level result container, mapping SSA names to `state_purge_per_ssa_name *` and decls to `state_purge_per_decl *`.
- `state_purge_per_tree` is the common base that stores the owning GCC `function`.
- `state_purge_per_ssa_name` tracks `m_snodes_needing_name` and exposes `needed_at_supernode_p`.
- `state_purge_per_decl` tracks both `m_snodes_needing_decl` and `m_snodes_taking_address`, plus worklist-processing helpers for backward and forward traversal.
- `state_purge_annotator` is a `dot_annotator` subclass used to embed purge results in graph dumps.

## Control Flow
- Consumers construct `state_purge_map` with a `supergraph`, `region_model_manager`, and logger.
- Per-SSA and per-decl objects are built lazily or eagerly through the map constructor and `get_or_create_data_for_decl`.
- Queries are point-based: `needed_at_supernode_p` answers whether the associated tree must still be present on entry to a given supernode.
- `on_duplicated_node` lets later supergraph transformations preserve purge facts when nodes are cloned.
- The annotator’s `add_node_annotations` hook provides a reporting path rather than analysis logic.

## Dependencies
- Declares against analyzer types such as `supergraph`, `supernode`, `region_model_manager`, and `dot_annotator`.
- Uses ordered hash maps keyed by GCC `tree` nodes.
- Depends on GCC IR classes like `function`, `gimple`, and decl/SSA tree codes.

## Integration Points
- This header is consumed by the purge analysis implementation in `state-purge.cc` and by analyzer components that simplify or visualize state.
- The split between per-SSA and per-decl classes reflects two distinct consumers: SSA precision for dataflow values and decl precision for addressable storage.

## Risks
- The API exposes raw owning pointers inside the maps, so lifetime remains manual and tied to `state_purge_map`.
- Query correctness depends on consumers respecting function boundaries; the types themselves do not enforce cross-function misuse beyond assertions.
- Because the analysis is supernode-based, any future change in supergraph granularity will affect purge precision and potentially API expectations.

## Test/Build Signals
- Declares explicit logging-oriented and annotation-oriented surfaces, indicating that inspectability is part of the design.
- Guarded by analyzer-only compilation through the surrounding analyzer build flow.
- The interface exposes duplication handling, a sign that regression coverage likely exists around graph rewriting scenarios.
