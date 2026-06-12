# Research: sources/gcc/gcc/gimple-range-cache.h

## Purpose
This header declares the cache layer that turns GCC's range engine into a reusable `range_query` implementation for SSA names. It exposes three cache forms for individual ranges and one orchestrating class, `ranger_cache`, that answers block, edge, and expression range queries while coordinating global ranges, on-entry block ranges, GORI edge reasoning, and inferred-range updates.

## Important APIs/Data Structures
`block_range_cache` stores per-SSA, per-basic-block entry ranges and exposes `set_bb_range`, `get_bb_range`, `bb_range_p`, and dump helpers. The class is the backbone for "range on entry to block" memoization.

`ssa_cache` is a dense global cache of `vrange_storage *` indexed by SSA version. It implements the `range_query` interface methods `has_range`, `get_range`, `set_range`, `merge_range`, `clear_range`, `clear`, and `range_of_expr`.

`ssa_lazy_cache` extends `ssa_cache` with an explicit activity bitmap so sparse users do not depend on zero-initialized vectors. Its `merge` API is used for combining temporary results.

`ranger_cache` is the integration point. It implements `range_query::range_of_expr` and `range_query::range_on_edge`, exposes `block_range`, `get_global_range`, `set_global_range`, `mark_stale`, `update_consumers`, `propagate_updated_value`, `register_inferred_value`, and `apply_inferred_ranges`, and keeps private helpers for dominance walks and def-based recomputation.

## Control Flow
The intended flow is: a client asks `ranger_cache` for a range, `ranger_cache` checks global or on-entry caches, optionally uses dominance information and edge reasoning to fill gaps, and then writes results back into the caches. Cache invalidation is timestamp-based rather than destructive: `mark_stale` and `update_consumers` signal recalculation pressure, while `set_global_range` can trigger downstream propagation into already-populated block caches.

## Dependencies
This header depends directly on `gimple-range-gori.h`, `gimple-range-infer.h`, and `gimple-range-phi.h`, which shows that the cache layer is not a standalone container. It is designed around GCC CFG concepts (`basic_block`, `edge`), SSA names (`tree`), and the generic range abstractions (`vrange`, `range_query`, `vrange_storage`, `vrange_allocator`) supplied elsewhere in the ranger subsystem.

## Integration Points
`ranger_cache` is the class other ranger components consume when they need a coherent view of current global ranges, edge-restricted ranges, and block-entry refinements. GORI queries use it for operand lookup. Inference code feeds back into it through `register_inferred_value` and `apply_inferred_ranges`. PHI and relation/oracle logic are indirectly part of the same pipeline because cached results are meant to be stable across repeated range folds.

## Risks
The API surface makes freshness management subtle. `get_global_range(..., current_p)` distinguishes "cached" from "current", so callers can easily misuse stale but present values if they ignore the timestamp contract. The presence of both dense and lazy caches also means behavior depends on SSA sparsity and CFG size heuristics, not just semantics.

The header also reveals that block ranges are computed on entry, not at arbitrary statement points. Any client assuming statement-local precision without going through `range_of_expr(stmt)` would lose context.

## Test/Build Signals
This file is a public declaration point for the ranger cache subsystem, so build failures here would fan out across any translation unit that includes ranger support. The design advertises debug dumping and explicit cache state inspection, which is a strong signal that GCC developers diagnose this subsystem via dumps rather than through local unit tests in the file itself.
