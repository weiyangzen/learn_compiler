# Research: sources/gcc/gcc/vr-values.h

## Purpose
`vr-values.h` exposes the public interface for range-driven GIMPLE simplification helpers used by GCC value-range propagation and related passes.

## Important APIs/data structures
- `class simplify_using_ranges`
  - constructor `simplify_using_ranges(range_query *query = NULL, int not_executable_flag = 0)`
  - destructor `~simplify_using_ranges()`
  - public entry points:
    - `bool simplify(gimple_stmt_iterator *)`
    - `bool fold_cond(gcond *)`
  - private helpers for conditional folding, compare simplification, arithmetic rewrites, switch pruning, float conversion narrowing, and internal-call lowering.
- `struct switch_update`
  - pairs a `gswitch *stmt` with a replacement label vector.
- Deferred state:
  - `vec<edge> to_remove_edges`
  - `vec<switch_update> to_update_switch_stmts`
  - `range_query *query`
  - `int m_not_executable_flag`
  - `vec<edge> m_flag_set_edges`
- Free functions:
  - `range_fits_type_p(const irange *, unsigned dest_precision, signop dest_sgn)`
  - `range_of_var_in_loop(vrange &, tree var, loop *, gimple *, range_query *)`

## Control flow
- The header establishes a single public façade: clients instantiate `simplify_using_ranges`, then repeatedly call `simplify` on statements or `fold_cond` directly on a `gcond`.
- Private method names show the internal dispatch model:
  - condition handling is split between direct folding, comparison narrowing, casted-compare simplification, and switch handling;
  - arithmetic handling is split by category: truth ops, div/mod, abs, bit ops, min/max, float conversions, internal builtins.
- CFG-sensitive edits are intentionally buffered in vectors and later cleaned by `cleanup_edges_and_switches`, which the implementation invokes from the destructor.

## Dependencies
- Directly depends on `value-query.h`, so the interface is anchored on `range_query`, `vrange`, and `irange`.
- Uses core GCC IR types such as `gcond`, `gswitch`, `gimple`, `tree`, `edge`, `loop`, and `vec`.

## Integration points
- This header is the contract implemented by [sources/gcc/gcc/vr-values.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/vr-values.cc).
- Any pass that already maintains a `range_query` can use this helper to canonicalize and simplify GIMPLE after range computation.
- The not-executable flag parameter lets the helper cooperate with passes that track temporary edge executability state.

## Risks
- The class is stateful rather than purely functional; incorrect reuse across unrelated CFG phases could accumulate deferred edge/switch updates unexpectedly.
- The destructor-based cleanup contract is easy to overlook if a caller embeds the object in unusual lifetimes.
- Because the header exposes only coarse entry points, many semantics live in the `.cc` file; consumers must understand side effects on CFG and SSA before use.

## Test/build signals
- No tests are declared here.
- The narrow API surface is a build signal: breakage in `value-query.h` or GIMPLE type declarations will surface quickly because this header is a transitive dependency for range-aware passes.
