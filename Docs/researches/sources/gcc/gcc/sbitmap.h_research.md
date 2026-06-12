# Research: sources/gcc/gcc/sbitmap.h

## Purpose
This header defines GCC’s simple bitmap abstraction for dense, fixed-universe bitsets. It provides the core data layout, inline bit operations, iteration helpers, and the public function declarations implemented in `sbitmap.cc`. The design targets fast dense-set operations used heavily by compiler analyses and schedulers.

## Important APIs/Data Structures
- Representation:
  - `SBITMAP_ELT_TYPE`: underlying machine word type (`unsigned HOST_WIDEST_FAST_INT`).
  - `SBITMAP_ELT_BITS`: number of usable bits per element.
  - `struct simple_bitmap_def`: header plus flexible trailing storage via `elms[1]`, with `n_bits` and element count `size`.
- Size/layout macros:
  - `SBITMAP_SET_SIZE(N)`: number of storage words required for `N` bits.
  - `SBITMAP_SIZE(BITMAP)`: exported logical bit count.
- Inline validation and single-bit primitives:
  - `bitmap_check_index`
  - `bitmap_check_sizes`
  - `bitmap_bit_p`
  - `bitmap_set_bit`
  - `bitmap_clear_bit`
- Iteration support:
  - `struct sbitmap_iterator`
  - `bmp_iter_set_init`
  - `bmp_iter_set`
  - `bmp_iter_next`
  - `EXECUTE_IF_SET_IN_BITMAP`
- Public lifecycle and bulk-operation API declarations:
  - allocation/resizing: `sbitmap_alloc`, `sbitmap_realloc`, `sbitmap_resize`, `sbitmap_vector_alloc`
  - predicates and scans: `bitmap_equal_p`, `bitmap_empty_p`, `bitmap_count_bits`, `bitmap_first_set_bit`, `bitmap_last_set_bit`, `bitmap_any_bit_in_range_p`, `bitmap_all_bits_in_range_p`
  - mutation/composition: `bitmap_clear`, `bitmap_set_range`, `bitmap_clear_range`, `bitmap_ones`, `bitmap_and`, `bitmap_ior`, `bitmap_xor`, `bitmap_and_compl`, `bitmap_not`, `bitmap_or_and`, `bitmap_and_or`, `bitmap_ior_and_compl`
  - diagnostics: `dump_bitmap`, `dump_bitmap_file`, `dump_bitmap_vector`, `debug`, `debug_raw`, `debug_bitmap`
- RAII wrapper:
  - `auto_sbitmap` manages allocation/free for scoped C++ use and disables copying/moving.

## Control Flow
The header’s runtime flow is concentrated in inline helpers:
1. Callers allocate bitmaps through the declared allocation functions.
2. Inline accessors validate indexes or matching sizes under checking builds.
3. Single-bit queries and updates compute `word = bitno / SBITMAP_ELT_BITS` and `shift = bitno % SBITMAP_ELT_BITS`.
4. Iteration starts with `bmp_iter_set_init`, skips zero words in `bmp_iter_set`, then advances bit-by-bit with `bmp_iter_next`.
5. Bulk algorithms and debugging functions are delegated to `sbitmap.cc`.

## Dependencies
- Requires GCC configuration/type headers to provide `HOST_WIDEST_FAST_INT`, assertion macros, and `ATTRIBUTE_UNUSED`.
- Uses plain `free` in inline `sbitmap_free` and `sbitmap_vector_free`, so allocation/free semantics must match the implementations in `sbitmap.cc`.
- Shares the `EXECUTE_IF_SET_IN_BITMAP` macro name with `bitmap.h`, as noted in the header comment, which is an intentional cross-module integration point.

## Integration Points
- Serves as the public contract for `sbitmap.cc`.
- Used by dense dataflow clients throughout GCC, including scheduler infrastructure and any pass that wants fixed-size dense bitsets.
- The iterator macro gives clients a standard, branch-light way to walk set bits without knowing the storage layout.
- `auto_sbitmap` makes the C-style allocation interface safer when used from C++-heavy parts of GCC.

## Risks
- `simple_bitmap_def` uses a classic trailing-array layout; misuse of allocation size or manual construction would corrupt memory.
- Inline `bitmap_check_index` and `bitmap_check_sizes` guard only checking builds; production builds rely on callers honoring invariants.
- The interface assumes dense bitsets; using it for sparse huge universes can create substantial memory and scan overhead.
- Copy and free semantics are manual for raw `sbitmap`, so ownership mistakes remain possible outside `auto_sbitmap`.

## Test/Build Signals
- The header exports a stable enough surface that many GCC units depend on it; signature breakage would cause broad compile fallout.
- Inline assertions provide debug-build validation for index bounds and matching bitmap sizes.
- Selftest coverage for range operations and bit-range queries lives in `sbitmap.cc`, which is the primary correctness signal for this API contract.
