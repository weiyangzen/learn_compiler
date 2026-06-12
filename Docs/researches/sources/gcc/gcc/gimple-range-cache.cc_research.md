# Research: sources/gcc/gcc/gimple-range-cache.cc

## Purpose
This implementation file builds the concrete storage and update machinery behind GCC's ranger caches. It provides block-entry caches for SSA names, global SSA caches, sparse/lazy cache variants, timestamp-based staleness tracking, propagation worklists, and the `ranger_cache` algorithms that reconcile global ranges, dominance-derived refinements, GORI edge restrictions, and inference side effects.

## Important APIs/Data Structures
The file defines three internal `ssa_block_ranges` implementations. `sbr_vector` is a dense per-BB vector with cached varying/undefined sentinels. `sbr_lazy_vector` keeps the same storage but adds a bitmap so untouched entries need not be zero-filled. `sbr_sparse_bitmap` compresses small repeated range states into 4-bit bitmap slots and pre-caches common pointer states such as varying, zero, and nonzero.

`block_range_cache` chooses among those representations based on CFG size thresholds (`param_vrp_sparse_threshold`, `param_vrp_vector_threshold`) and provides the public set/get/dump behavior declared in the header.

`ssa_cache` and `ssa_lazy_cache` implement global range storage. `ssa_cache::merge_range` intersects new information with the existing global range, while `ssa_lazy_cache` overlays an explicit active bitmap for sparse temporary caches.

Two important internal helpers drive freshness and propagation. `temporal_cache` timestamps SSA names and records "always current" entries using negative timestamps. `update_list` is a BB worklist plus a propagation-failure bitmap used when refreshed global values must update existing on-entry block caches.

## Control Flow
`ranger_cache` initialization constructs relation, inference, and GORI oracles up front, scans every basic block to precompute export candidates, and creates the propagation/update machinery. Normal query flow goes through `range_of_expr`, `range_on_edge`, or `block_range`.

For local/global queries, `range_of_expr` chooses among `range_of_def`, `entry_range`, and `edge_range`. `range_of_def` prefers the global cache and falls back to statement folding or legacy globals. `entry_range` first checks whether the name can ever vary on edges; invariant names are answered directly from the defining/global range. Variant names consult the block-entry cache, then `range_from_dom`, then finally `range_of_def`.

`range_from_dom` is the main precision-recovery path. It walks upward through dominators, accumulates inferred ranges, finds a cached dominator or definition anchor, and then replays single-predecessor and selected multi-predecessor edges back down. Multi-predecessor joins are handled by `resolve_dom`, which caches the dominator value and unions incoming edge ranges.

When a name's global range changes, `set_global_range` timestamps it, potentially marks it invariant, and invokes `propagate_updated_value`. That seeds `update_list`, and `propagate_cache` repeatedly recomputes already-cached on-entry values from predecessor edges until the affected frontier stabilizes.

`fill_block_cache` handles cold misses for `block_range`. It backwalks from the query block to the definition block, seeds missing predecessors with undefined, records where updates are needed, and then delegates to `propagate_cache` to fill the concrete ranges.

`apply_inferred_ranges` is the side-effect hook during block walks. It builds a `gimple_infer_range`, registers the inferred exits with the inference oracle, and optionally injects the refined value into the current block's on-entry cache through `register_inferred_value`.

## Dependencies
This file depends heavily on GCC CFG and SSA infrastructure (`tree-cfg.h`, `gimple-iterator.h`, `cfganal.h`), range storage utilities (`value-range-storage.h`), the generic fold/query layer (`gimple-range.h`), and target/attribute facilities for some global-range fallbacks. It also assumes dominance info and relation/infer/GORI oracles can be created by surrounding ranger infrastructure.

## Integration Points
The implementation is the glue layer between:

- `fold_range` and statement-based recomputation.
- GORI edge reasoning through `gori().edge_range_p` and `gori_ssa()->depend1/depend2`.
- Inferred range tracking through `infer_oracle().maybe_adjust_range` and `apply_inferred_ranges`.
- Relation/equivalence logic when dominance fills can be refined by equivalent SSA names.

Any pass using the ranger query object indirectly relies on this file's consistency guarantees.

## Risks
The code deliberately trades simplicity for performance. Range storage can silently degrade from precise values to varying when sparse bitmap slots are exhausted. `sbr_sparse_bitmap` also relies on obstack-style lifetime; overwritten entries leak until allocator teardown by design.

Correctness depends on dominance and CFG assumptions. The implementation explicitly avoids some PHI/SCEV cycles, skips backedges in dominance replay, and special-cases entry/exit blocks. If those assumptions are violated by transient IR states, callers may receive conservative or undefined ranges rather than precise answers.

Staleness is another risk area. Values can be present in caches but not current, and propagation only revisits blocks that already have active cache entries. That is efficient, but it means precision depends on prior query history.

## Test/Build Signals
The file contains a dedicated `DEBUG_RANGE_CACHE` path, detailed dump printing, and many `gcc_checking_assert` invariants, which indicates heavy reliance on dump-driven debugging and checking builds. Build sensitivity is high because the file references multiple tuning params (`param_ranger_debug`, `param_vrp_sparse_threshold`, `param_vrp_vector_threshold`) and several ranger subsystems. There are no local tests here; validation is expected through GCC checking builds and the broader testsuite exercising VRP/ranger behavior.
