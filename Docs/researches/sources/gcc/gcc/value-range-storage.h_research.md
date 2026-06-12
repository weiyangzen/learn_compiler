# Research: sources/gcc/gcc/value-range-storage.h

## Purpose
`value-range-storage.h` declares the compact storage and allocation interfaces used to persist GCC `vrange` objects. It separates live range semantics from memory-efficient serialized representations.

## Important APIs/Data Structures
- `class vrange_allocator`: front-end allocator that can target either GC memory or obstack-backed transient memory.
- `class vrange_storage`: abstract storage wrapper with subtype-dispatching helpers `alloc`, `get_vrange`, `set_vrange`, `fits_p`, and `equal_p`.
- `class irange_storage`: variable-sized packed storage for integer multiranges plus explicit bitmask data.
- `class prange_storage`: compressed pointer-range storage using `prange_kind` and `prange_format`.
- `class frange_storage`: fixed-size floating-range storage capturing kind, endpoints, and NaN flags.
- Global constructors:
  - `ggc_alloc_vrange_storage(tree type)`
  - `ggc_alloc_vrange_storage(const vrange &)`

## Control Flow
- Callers allocate storage through `vrange_allocator` or the GC helpers.
- `vrange_storage` acts as the polymorphic handoff point: callers treat cached data as generic storage, then reconstruct the correct live range subclass later.
- `irange_storage` and `prange_storage` both use trailing variable-sized payloads, but with different policies:
  - integer storage scales with subrange count and per-`wide_int` limb lengths;
  - pointer storage first classifies the range into a compact format and stores only the needed trailing words.
- `frange_storage` is simpler because all floating ranges share one fixed structural shape.

## Dependencies
- Relies on the `vrange`, `irange`, `prange`, and `frange` classes from [`value-range.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.h).
- Depends on GCC allocation and trailing-wide-int utilities, plus `REAL_VALUE_TYPE`, `wide_int`, and tree precision/sign metadata.
- Uses GCC's `GTY` annotations so storage instances can participate in garbage collection marking.

## Integration Points
- This header is the storage contract used by global SSA range metadata and by any subsystem needing durable cached range state.
- `value-query.cc` and other consumers do not need to know each subtype's memory layout; they only interact through these declarations.
- The `clone_varying` and `clone_undefined` entry points make it easy for callers to preallocate canonical storage for a type before filling in specific facts.

## Risks
- The declarations expose several storage internals, including friend-like coupling to `irange/prange/frange`; API misuse can corrupt invariant-sensitive cached facts.
- `fits_p` semantics are subtype-specific and intentionally narrow, so callers cannot assume it validates all shape constraints.
- Variable-sized trailing storage means implementation and declaration must remain synchronized around sizing formulas and field order.

## Test/Build Signals
- No tests live in the header.
- The design includes explicit `dump`, `equal_p`, and `fits_p` hooks that support checking builds and debugging.
- Runtime verification is mainly provided by the implementation in [`value-range-storage.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-storage.cc), which asserts round-trips and calls `verify_range` on reconstruction.
