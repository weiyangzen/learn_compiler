# Research: sources/gcc/gcc/analyzer/store.h

## Purpose
`store.h` defines the analyzer's memory-store abstraction: a region-clustered, ternary-style model for representing known, unknown, and implicit initial memory contents. It provides the type system and public API used by the analyzer to bind, invalidate, query, merge, and serialize memory state.

## Important APIs/Data Structures
- File-level design comment: memory is partitioned by base region into clusters so unrelated objects do not interfere, while symbolic regions preserve alias uncertainty.
- `uncertainty_t`: records svalues that may still be bound or may carry mutable state after unknown effects, without bloating persistent program state.
- `binding_key` hierarchy:
  - `concrete_binding`: non-empty concrete bit range within a cluster.
  - `symbolic_binding`: symbolic subregion key when offsets/sizes are not concrete.
- `bit_range` and `byte_range`: low-level range types supporting containment, overlap, offsetting, mask decoding, JSON dumping, and byte/bit conversion.
- `concrete_binding_map`: ordered concrete slice map with insertion, overlap removal, constructor expansion, complexity estimation, validation, and dumping.
- `binding_map`: mixed binding container with concrete map plus symbolic vector, custom iterators, hashing, JSON/tree dumping, and overlap-removal API.
- `binding_cluster`: per-base-region state with `m_map`, `m_escaped`, `m_touched`, and APIs for bind/query/merge/escape handling.
- `store`: top-level mapping from base region to `binding_cluster`, plus alias evaluation, canonicalization, summary replay, unknown-call handling, and path-variable recovery.
- `store_manager`: interns `concrete_binding` and `symbolic_binding` objects and provides access to the shared `region_model_manager`.

## Control Flow
- The header advertises a write pipeline centered on `store::set_value`, with helper operations for clobbering, purging, filling, zero-filling, and marking regions unknown.
- Reads flow through `store::get_any_binding`, then through cluster-level helpers such as `get_binding`, `get_binding_recursive`, `get_any_binding`, and `maybe_get_compound_binding`.
- Merge behavior is split between `store::can_merge_p` and `binding_cluster::can_merge_p`, indicating a two-level merge: first by base region, then by per-key cluster contents.
- Unknown/external side effects propagate through `mark_as_escaped`, `on_unknown_fncall`, `escaped_p`, and `purge_state_involving`.
- Summary/path repair integration is exposed through `loop_replay_fixup`, `replay_call_summary`, `replay_call_summary_cluster`, and path-variable extraction methods.

## Dependencies
- Includes `text-art/tree-widget.h` and `analyzer/complexity.h` directly.
- Depends on many analyzer and GCC runtime types via forward declarations and transitive includes: `region`, `svalue`, `region_model_manager`, `model_merger`, `logger`, `call_summary_replay`, `gcall`, `gasm`, `tree`, `pretty_printer`, `json::object`, and container/hash utilities.
- Uses GCC-specific primitives such as `bit_offset_t`, `bit_size_t`, `byte_offset_t`, `hashval_t`, `tristate`, and GCC hash/consolidation maps.

## Integration Points
- This header is the interface between the analyzer's `region_model` and the underlying memory-state implementation.
- `store_manager` ties stores back to the global `region_model_manager`, so key interning and svalue creation stay consistent across analysis states.
- Dump, JSON, and text-art APIs integrate the store with diagnostics, debugging, and visualization tooling.
- `store` and `binding_cluster` APIs are designed for supergraph/exploded-graph consumers that need mergeability, replay, and path-sensitive state queries.

## Risks
- The type layout encodes strong invariants that callers must respect: concrete bindings cannot overlap, clusters cannot simultaneously retain arbitrary symbolic and concrete bindings, and some APIs assume trackable/non-empty regions.
- The public API exposes several precision-recovery and conservative-invalidation paths (`mark_region_as_unknown`, `escaped_p`, `canonicalize`) whose misuse could either hide bugs or create false positives.
- Because `store` owns raw `binding_cluster *` values and `store_manager` interns raw key objects, lifetime correctness depends on disciplined analyzer-wide ownership rather than RAII wrappers.

## Test/Build Signals
- Enabled only under `ENABLE_ANALYZER`.
- The header itself carries no tests, but its API surface is exercised by `store.cc` selftests and analyzer runtime assertions.
- The presence of `validate`, hashing, equality, JSON dump, and tree-widget methods indicates the implementation is expected to support both checking builds and debugging/inspection workflows.
