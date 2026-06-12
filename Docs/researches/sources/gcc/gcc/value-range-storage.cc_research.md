# Research: sources/gcc/gcc/value-range-storage.cc

## Purpose
`value-range-storage.cc` implements compact heap/GC storage for `vrange` objects. It serializes `irange`, `prange`, and `frange` into layout-specific storage classes so GCC can cache range facts efficiently in SSA metadata.

## Important APIs/Data Structures
- Allocator layer:
  - `vrange_internal_alloc`
  - `vrange_obstack_alloc`
  - `vrange_ggc_alloc`
  - `vrange_allocator`
- Polymorphic storage entry points:
  - `vrange_storage::alloc`
  - `vrange_storage::set_vrange`
  - `vrange_storage::get_vrange`
  - `vrange_storage::fits_p`
  - `vrange_storage::equal_p`
- Concrete storage implementations:
  - `irange_storage`
  - `prange_storage`
  - `frange_storage`
- GC helpers:
  - `ggc_alloc_vrange_storage(tree type)`
  - `ggc_alloc_vrange_storage(const vrange &)`

## Control Flow
- `vrange_allocator` selects either obstack or GGC allocation and exposes a uniform `clone/alloc/free` API.
- `vrange_storage::alloc` dispatches by runtime range subtype using `is_a/as_a`, creating the matching compact storage object.
- `set_vrange` writes subtype-specific state into already-sized storage after asserting that the payload fits.
- `get_vrange` reconstructs a live `vrange` object from storage into a caller-supplied temporary of the right subclass.
- `irange_storage` is the most complex path:
  - it stores kind, precision, number of subranges, all lower/upper bounds as packed `HOST_WIDE_INT` sequences, and the explicit bitmask value/mask pair;
  - reconstruction either writes directly into the destination buffer when capacity is sufficient or rebuilds piecewise with unions otherwise.
- `prange_storage` uses a compressed format classification (`PR_UNDEFINED`, `PR_VARYING`, `PR_ZERO`, `PR_NONZERO`, `PR_FULL`, `PR_OTHER`) so common pointer states avoid storing endpoints.
- `frange_storage` stores kind, endpoints, and NaN sign flags, then reconstructs through the public `frange` constructor to re-canonicalize for the consuming type.

## Dependencies
- Depends on GCC allocation infrastructure: obstacks, GGC, placement new, and trailing-wide-int utilities.
- Uses the range object model from [`value-range.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.h) and higher-level range helpers from `gimple-range.h`.
- Tightly coupled to `wide_int`, `REAL_VALUE_TYPE`, and type-precision/sign queries.

## Integration Points
- `SSA_NAME_RANGE_INFO` and other cached range sites rely on these storage types to persist `vrange` data without keeping heavyweight temporary objects alive.
- `value-query.cc` reads global SSA range info through this storage layer via `get_vrange`.
- The `ggc_alloc_vrange_storage` helpers make this file the canonical bridge between range analysis and GCC's garbage-collected metadata storage.

## Risks
- Storage correctness depends on exact agreement between live range invariants and serialized layout; any representation drift in `irange`, `prange`, or `frange` requires coordinated updates here.
- `frange_storage` deliberately reconstructs via constructors because inlining can change type restrictions; this is safer but highlights that naive bitwise restoration would be wrong.
- `irange_storage::fits_p` only checks subrange count, so callers must still ensure type compatibility.
- Comments document a known precision issue for some floating ranges during storage round-trip, and the implementation explicitly skips strict read-back checking for `frange`.
- Pointer compression via `prange_format` is efficient but easy to break if new canonical pointer states are introduced.

## Test/Build Signals
- No dedicated local selftests exist in this file.
- There are strong checking hooks:
  - `set_vrange` round-trips non-floating ranges in checking builds and asserts equality.
  - `get_irange/get_prange` call `verify_range` when assertions are enabled.
  - debug dump helpers exist for stored integer ranges.
- Broader validation comes from the range selftests in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc), especially the test that writes and rereads a global floating range.
