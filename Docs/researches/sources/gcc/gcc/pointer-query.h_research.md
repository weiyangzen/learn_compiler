# Research: sources/gcc/gcc/pointer-query.h

## Purpose
`pointer-query.h` declares GCC's pointer/object-size query framework. It defines the result containers, recursion limiter, cache interface, and public helper functions that other diagnostics code can use to reason about pointed-to objects and access bounds.

## Important APIs/data structures
- `ssa_name_limit_t` tracks visited PHIs and remaining SSA-chain budget to stop recursive pointer chasing.
- `access_ref` models one pointer-derived access:
  - identity in `ref`,
  - offset range in `offrng`,
  - size range in `sizrng`,
  - auxiliary state such as `deref`, `base0`, `parmarray`, and `trail1special`.
- `pointer_query` wraps an optional `range_query` and a small cache of `access_ref` results for SSA names.
- `access_data` groups source/destination `access_ref` objects plus bound ranges for built-ins such as `memcpy`.
- `size_range_flags` controls size-range interpretation through `SR_ALLOW_ZERO` and `SR_USE_LARGEST`.
- Public function family:
  - `get_size_range`
  - `gimple_call_alloc_size`
  - `compute_objsize` overloads
  - `field_at_offset`
  - `array_elt_at_offset`
  - `build_printable_array_type`

## Control flow
- This is a declaration header, so runtime control flow is mostly deferred to `pointer-query.cc`.
- The notable inline wrappers are the lightweight `compute_objsize` overloads that default `stmt` or `range_query` arguments and route callers to the full implementation.
- `access_ref` exposes small inline predicates such as `offset_zero`, `ref_declared`, `set_max_size_range`, and `add_max_offset`, which shape later reasoning without doing full computation.

## Dependencies
- Forward-declares `pointer_query` and `range_query` to keep consumers lighter.
- Uses GCC-specific types such as `tree`, `gimple`, `gphi`, `offset_int`, `bitmap`, `auto_vec`, and `wide_int`, so it sits in the middle-end diagnostics layer rather than as a standalone utility.
- Couples directly to [`pointer-query.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/pointer-query.cc) for implementation.

## Integration points
- Consumers can cache repeated SSA-based queries by reusing one `pointer_query` instance.
- The `compute_objsize` overload set supports both newer `access_ref`-centric callers and legacy callers that still want `(decl, off)` outputs.
- `access_data` is designed specifically for built-in access checking and allows separate source and destination bound handling.
- The header is positioned to serve diagnostics around array bounds, string operations, allocation size checks, and object-size builtins.

## Risks
- `access_ref` carries many interacting flags and ranges; misuse by callers can produce internally consistent but semantically misleading diagnostics.
- The presence of legacy/transitional APIs means multiple call styles coexist, increasing the chance of stale usage patterns.
- `pointer_query` cache semantics assume SSA names and object-size type are enough to key stable results in common cases; callers that need more context must avoid over-relying on cached answers.

## Test/build signals
- The API surface is assert-heavy in the implementation and designed for debug dumping, which is a strong signal that checking builds are part of expected validation.
- No tests are declared in the header itself.
- Build signal is broad: many diagnostics or object-size consumers would fail to compile if signatures drift, so interface breakage is likely to surface quickly.
