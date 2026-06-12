# Research: sources/gcc/gcc/vec.cc

## Purpose
`vec.cc` provides the out-of-line support code for GCC's vector container framework. It tracks vector allocation statistics, implements shared utility routines such as growth calculation and `string_slice` helpers, adds checking support for comparator correctness, and hosts the selftests that exercise the inline-heavy `vec.h` API.

## Important APIs/Data Structures
- `class vec_usage : public mem_usage`: extends memory accounting with item counts and element size, plus dump helpers.
- `static mem_alloc_description<vec_usage> vec_mem_desc`: allocation-statistics registry for vectors.
- `vec_prefix` support:
  - `register_overhead`
  - `release_overhead`
  - `calculate_allocation_1`
- Statistics entry point: `dump_vec_loc_statistics`.
- `string_slice` helpers:
  - `tokenize`
  - `strcmp`
  - `strip`
- Checking-only comparator validation:
  - `qsort_chk_error`
  - `qsort_chk`
- Selftests in `namespace selftest`, ending in `vec_cc_tests`.

## Control Flow
1. Allocation accounting begins when vector storage calls `vec_prefix::register_overhead`; the function registers a descriptor, records overhead bytes, and updates item and peak-item counts.
2. `release_overhead` performs the inverse when vector storage is freed and tolerates missing descriptors by registering them lazily first.
3. `calculate_allocation_1` implements GCC's growth policy: initialize at 4 elements, double while small, then grow at 1.5x, but never below the requested size.
4. `string_slice::tokenize` scans a slice for delimiter bytes, returns the token before the first delimiter, and mutates the caller's slice to the remaining suffix or invalid.
5. `qsort_chk` inspects already-sorted output in spans of equal elements to verify anti-symmetry and transitivity of the comparator, failing through `internal_error` when the contract is broken.
6. The selftest suite exercises initialization, push/pop/grow/insert/remove operations, sorting/reversing, ownership helpers, and the `string_slice` utilities.

## Dependencies
- Built for both generator programs and the compiler, using `bconfig.h` under `GENERATOR_FILE` and `config.h` otherwise.
- Depends on GCC memory-statistics infrastructure (`mem_usage`, `mem_alloc_description`) and checking/diagnostic facilities.
- Includes `hash-table.h` and `selftest.h`; non-generator builds also use `input.h` and `diagnostic-core.h`.

## Integration Points
- `vec.h`'s inline allocation paths call the `vec_prefix` methods defined here.
- GCC memory-usage reporting can call `dump_vec_loc_statistics` to summarize vector allocation hot spots.
- `string_slice` behavior defined here backs parsing helpers exposed in `vec.h`.
- Selftests validate the semantics promised by `vec.h`, especially for heap-backed `auto_vec`, ordered/unordered removal, sorting, and ownership wrappers.

## Risks
- The memory-accounting code must stay in sync with all allocator paths in `vec.h`; missing registration or mismatched release sizes would skew statistics.
- `qsort_chk` is only compiled in checking builds, so comparator bugs may still slip through release builds.
- `string_slice::tokenize` intentionally allows empty tokens and embedded NUL delimiters; callers expecting C-string semantics can misuse it.

## Test/Build Signals
- Strong local test signal: `vec_cc_tests()` runs many focused selftests under `CHECKING_P`.
- The selftests cover container growth, mutation, ownership (`auto_delete_vec`), sorting, iteration, and `string_slice` behavior.
- Generator vs. compiler conditional includes are an explicit build signal that this support code must compile in both environments.

