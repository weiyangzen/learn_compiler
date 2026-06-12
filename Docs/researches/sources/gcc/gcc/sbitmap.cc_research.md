# Research: sources/gcc/gcc/sbitmap.cc

## Purpose
This file implements GCC’s dense simple bitmap operations: allocation, resizing, bit-range mutation, set algebra, scans, dump helpers, and selftests. It is the backing implementation for the `sbitmap.h` API used by compiler analyses that need compact fixed-size bitsets.

## Important APIs/Data Structures
- Internal aliases:
  - `sbitmap_ptr`
  - `const_sbitmap_ptr`
- Allocation and storage helpers:
  - `sbitmap_size_bytes`
  - `sbitmap_alloc`
  - `sbitmap_resize`
  - `sbitmap_realloc`
  - `sbitmap_vector_alloc`
- Core mutation/query operations:
  - `bitmap_copy`
  - `bitmap_equal_p`
  - `bitmap_empty_p`
  - `bitmap_clear_range`
  - `bitmap_set_range`
  - `bitmap_all_bits_in_range_p`
  - `bitmap_any_bit_in_range_p`
  - `bitmap_count_bits`
  - `bitmap_clear`
  - `bitmap_ones`
- Set algebra:
  - `bitmap_ior_and_compl`
  - `bitmap_not`
  - `bitmap_and_compl`
  - `bitmap_intersect_p`
  - `bitmap_and`
  - `bitmap_xor`
  - `bitmap_ior`
  - `bitmap_subset_p`
  - `bitmap_or_and`
  - `bitmap_and_or`
- Scan and debug utilities:
  - `bitmap_first_set_bit`
  - `bitmap_last_set_bit`
  - `dump_bitmap`
  - `dump_bitmap_file`
  - `dump_bitmap_vector`
  - `debug_raw`
  - `debug_bitmap`
  - `debug`
- Selftest entrypoint under `#if CHECKING_P`:
  - `selftest::sbitmap_cc_tests`

## Control Flow
1. Allocation functions compute word count from `SBITMAP_SET_SIZE`, allocate a header plus trailing elements, and populate `n_bits` and `size`.
2. Resize logic distinguishes growth from shrink:
   - growth may zero-fill or one-fill new storage depending on `def`;
   - shrink masks off surplus bits in the final word.
3. Range operations split work into three phases:
   - partial first word,
   - full-word `memset` loop,
   - residual tail word.
4. Boolean bitmap operations scan word-by-word, compute a temporary result, write it to destination, and accumulate a `changed` word to report whether output mutated.
5. Search helpers either iterate set bits (`bitmap_first_set_bit`) or scan backward word-by-word (`bitmap_last_set_bit`).
6. Debug helpers print raw bit patterns or logical set members.
7. Under checking builds, selftests allocate temporary bitmaps, exercise range mutation and range-query logic, and assert consistency against `bitmap_bit_p`.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, `sbitmap.h`, and `selftest.h`.
- Uses GCC allocation helpers `xmalloc` and `xrealloc` rather than plain `malloc`.
- Relies on host bit-width macros and compiler builtins such as `__builtin_popcount[l][l]` when available.
- The selftest section depends on GCC’s `ASSERT_*` testing macros.

## Integration Points
- Implements the declarations exported by `sbitmap.h`.
- Provides debugging hooks used interactively in GCC debugging sessions through `DEBUG_FUNCTION`.
- Supplies foundational set operations for passes that use `sbitmap`, including classic dataflow and scheduling code.
- The selftest entrypoint integrates with GCC’s checking-build selftest harness rather than standalone unit-test infrastructure.

## Risks
- Bit-range code is boundary-sensitive; off-by-one mistakes around `count`, `end_bitno`, and last-word masks would cause silent corruption.
- `bitmap_copy` asserts only that `src->size <= dst->size` but copies `dst->size` words, so correctness depends on caller discipline and matching logical sizes.
- Dense word-by-word algorithms are fast for compact universes but can be expensive if used on very large sparse domains.
- The fallback popcount logic is legacy compatibility code and increases maintenance surface even if rarely used on modern toolchains.

## Test/Build Signals
- `#include "selftest.h"` plus `selftest::sbitmap_cc_tests` provides explicit in-file correctness coverage for `bitmap_set_range` and `bitmap_any_bit_in_range_p`.
- Assertion-heavy helpers in `sbitmap.h` and internal invariants in resize/range paths provide debug-build safety nets.
- Because many GCC components depend on these primitives, regressions here would usually surface quickly as broad pass failures or miscompilations.
