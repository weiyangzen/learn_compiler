# Research: sources/gcc/gcc/gimple-range.h

## Purpose
`gimple-range.h` declares GCC's main GIMPLE-range query interfaces. It defines the general-purpose `gimple_ranger` used by passes that want statement-, block-, edge-, and function-level range information, and `dom_ranger`, a lighter DOM-walk-oriented variant for fast VRP.

## Important APIs/Data Structures
`gimple_ranger` derives from `range_query` and exposes:
- `range_of_stmt`, `range_of_expr`, `range_on_edge`, `range_on_entry`, `range_on_exit`.
- `update_range_info` overloads and `export_global_ranges`.
- dump/debug helpers plus `dump_bb`.
- statement transformation helpers `fold_stmt`, `register_inferred_ranges`, and `register_transitive_inferred_ranges`.
- `const_query()` to expose a read-only view of known global values.

Its key state is `ranger_cache m_cache`, `range_tracer tracer`, `basic_block current_bb`, a work vector `m_stmt_list` for dependency prefill, and `auto_edge_flag non_executable_edge_flag`.

The free functions `enable_ranger` and `disable_ranger` manage the ranger instance attached to `function::x_range_query`.

`dom_ranger` also derives from `range_query`, but is optimized for a single dominator-order walk. It provides `pre_bb` and `post_bb` to manage block-entry context ranges and maintains:
- `ssa_cache m_global` for global values,
- `vec<ssa_lazy_cache*> m_bb` for active contextual ranges per block,
- `m_freelist` and `bitmap_obstack` for cache reuse,
- its own `range_tracer`.

## Control Flow
The header encodes two operating models:
- `gimple_ranger`: on-demand, global ranger queries that may recursively resolve dependencies and update caches.
- `dom_ranger`: a client-managed preorder/postorder block walk where the caller informs the ranger when entering and leaving blocks.

For the normal ranger, clients typically enable it for a function, query ranges through the virtual interface, optionally export global ranges, and disable it. For DOM-based users, callers bracket block processing with `pre_bb` and `post_bb` and ask for `range_of_stmt`, `range_of_expr`, or `range_on_edge` within that traversal.

## Dependencies
The header aggregates much of the ranger stack by including `ssa.h`, `range.h`, `value-query.h`, `gimple-range-op.h`, `gimple-range-trace.h`, `gimple-range-edge.h`, `gimple-range-fold.h`, `gimple-range-gori.h`, and `gimple-range-cache.h`. It therefore acts as the umbrella interface for most range-engine consumers.

## Integration Points
Many of the other listed files build on this interface:
- `gimple-range-path.*` uses `gimple_ranger` as its root query.
- `gimple-range-phi.*` updates range info through `range_query`.
- `gimple-range-trace.*` is included here to wire tracing into all ranger users.
- selftests derive directly from `gimple_ranger`.

## Risks
This is a central abstraction boundary, so misuse tends to have system-wide impact. The API permits both lazy and context-sensitive answers, which means callers need to be clear whether they want global, statement-local, edge-local, or block-entry semantics. `dom_ranger` has an especially strict usage contract: callers must walk in dominator order and call `pre_bb`/`post_bb` correctly or contextual ranges will be wrong.

## Test/Build Signals
The header itself contains no executable tests, but it is the public surface exercised by ranger selftests, by the tracing helpers, and by multiple optimization and diagnostics passes in the listed sources.
