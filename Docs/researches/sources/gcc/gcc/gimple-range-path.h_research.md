# Research: sources/gcc/gcc/gimple-range-path.h

## Purpose
`gimple-range-path.h` declares `path_range_query`, a `range_query` specialization that answers value-range questions as if execution followed one explicit CFG path. The class is used for jump-threading and path-sensitive reasoning where ordinary dominator-based ranger state is too coarse.

## Important APIs/Data Structures
`path_range_query` inherits the standard ranger query surface and overrides `range_of_expr` and `range_of_stmt` so callers can ask for path-exit values using the same interface as `gimple_ranger`. Construction either binds the object immediately to a reversed basic-block path plus optional dependency bitmap, or creates an empty query that can later be reinitialized with `reset_path`.

The core stored state is:
- `ssa_lazy_cache m_cache` for path-local SSA ranges.
- `auto_vec<basic_block> m_path` storing the analyzed path in reverse order, with `path[0]` as the exit block.
- `auto_bitmap m_exit_dependencies` tracking SSA names that matter to the exit condition or caller-provided dependency set.
- `gimple_ranger &m_ranger` for fallback resolution of values defined outside the path.
- `m_pos`, `m_resolve`, and `m_undefined_path` to track traversal state, whether external resolution/relations are enabled, and whether path evaluation reached undefined ranges.

The private API groups into cache helpers (`get_cache`), dependency discovery (`compute_exit_dependencies`, `add_to_exit_dependencies`), path execution (`compute_ranges`, `compute_ranges_in_block`, `compute_ranges_in_phis`), PHI handling (`ssa_range_in_phi`, `compute_phi_relations`, `maybe_register_phi_relation`), and relation maintenance (`compute_outgoing_relations`, `relations_may_be_invalidated`, `get_path_oracle`).

## Control Flow
Typical use is:
1. Construct a `path_range_query` with a `gimple_ranger`.
2. Call `reset_path` with a reversed CFG path and optional dependency bitmap.
3. Let `compute_ranges` walk from path entry to exit, precomputing ranges and relations only for relevant SSA names.
4. Query `range_of_expr` or `range_of_stmt` at the exit context.

The navigation helpers (`entry_bb`, `exit_bb`, `curr_bb`, `prev_bb`, `next_bb`, `move_next`) encode that traversal protocol directly in the class interface.

## Dependencies
This header depends on GCC range infrastructure types that are declared elsewhere in the listed files: `range_query`, `gimple_ranger`, `ssa_lazy_cache`, and `path_oracle`. It also depends on CFG entities like `basic_block`, `edge`, `gphi`, `gimple`, bitmap containers, and GCC vector helpers.

## Integration Points
`path_range_query` is declared as a `friend` consumer of `gimple_ranger`, which signals close integration with the main ranger cache/oracle state declared in `gimple-range.h`. The class is also designed to interoperate with GORI export/import tracking and relation oracles through methods such as `compute_outgoing_relations` and `compute_phi_relations`, even though those collaborators are defined outside this header.

## Risks
The reversed-path convention is easy to misuse because callers must provide blocks with the exit at index 0. The class also mixes precomputed local cache state with optional fallback to the global ranger; incorrect dependency selection or path reset discipline could yield stale or underconstrained answers. Relation invalidation around backedges is called out explicitly in the API surface, indicating loop handling is delicate.

## Test/Build Signals
This header has no standalone tests or build hooks, but it is part of the ranger subsystem exposed through `gimple-range.h` and debug dumping through the tracing support. Its correctness is indirectly exercised by ranger selftests and any passes that use path-sensitive jump-threading queries.
