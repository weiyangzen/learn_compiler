# Chunk Research: chunk_9112465a0c1d_0001

Source path: `sources/llvm-project/libc/src/__support/ryu_constants.h`
Line range: 1-4354

## Scope

This chunk is almost the entire `ryu_constants.h` support header for LLVM libc floating-point-to-decimal conversion. It contains the license/header guard, two small standard includes, table sizing constants, and most of the constexpr lookup data used by the Ryu Printf table mode in `float_to_string.h`.

The content is data-only C++ header material. There are no functions, classes, namespaces, templates, runtime branches, allocations, or mutable objects in this chunk. The visible declarations are all global `constexpr` constants.

The chunk ends inside the `POW10_SPLIT_2` initializer at line 4354. The final entries, the closing `};`, and the include-guard `#endif` are outside this requested range.

## APIs And Data Defined

- Include guard:
  - Opens `LLVM_LIBC_SRC___SUPPORT_RYU_CONSTANTS_H`.
- Includes:
  - `hdr/stdint_proxy.h` for fixed-width integer types.
  - `<stddef.h>` for `size_t`.
- Table sizing constants:
  - `TABLE_SHIFT_CONST = 120`: shift constant used by table-mode multiplication in `FloatToString<T>`.
  - `IDX_SIZE = 16`: exponent bucket width used to index table slices.
  - `MID_INT_SIZE = 192`: width of intermediate integer table values consumed as `UInt<MID_INT_SIZE>`.
- Positive-exponent decimal block tables:
  - `POW10_OFFSET[64]`: offset table mapping an exponent bucket index to the start of that bucket in `POW10_SPLIT`.
  - `POW10_SPLIT[1224][3]`: 1224 precomputed 192-bit values represented as three `uint64_t` limbs. The initializer is complete in this chunk, closing at line 1252.
- Negative-exponent decimal block tables:
  - `POW10_OFFSET_2[69]`: offset table mapping a negative exponent bucket to the start of that bucket in `POW10_SPLIT_2`. It includes a sentinel final offset `3133`.
  - `MIN_BLOCK_2[69]`: per-bucket minimum negative decimal block index that can be nonzero. Consumers use this to skip leading zero blocks after the decimal point.
  - `POW10_SPLIT_2[3133][3]`: precomputed 192-bit values for digits after the decimal point. This chunk contains the declaration and the first 3086 initializer rows, through line 4354. The remaining 47 rows and close are in the next range.

The constants are part of the header-level API consumed by token-visible names, not by accessors. Any source including this header can directly reference these names.

## Control Flow

There is no executable control flow in this chunk. Its effect is through compile-time data selected by consumer code.

The primary consuming flow visible in `sources/llvm-project/libc/src/__support/float_to_string.h` is:

1. `float_to_string.h` includes `ryu_constants.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is not set and `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` is not set.
2. For positive decimal blocks, `FloatToString<T>::get_positive_block()` computes `idx = ceil(exponent / IDX_SIZE)`, reads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`, uses `TABLE_SHIFT_CONST` as the shift constant, and passes the 192-bit value to `internal::mul_shift_mod_1e9()`.
3. For negative decimal blocks, `FloatToString<T>::get_negative_block()` computes `idx = -exponent / IDX_SIZE`, checks `block_index` against `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, bounds it against `POW10_OFFSET_2[idx + 1]`, then reads `POW10_SPLIT_2[p]`.
4. `zero_blocks_after_point()` uses `MIN_BLOCK_2[-exponent / IDX_SIZE]` in table mode to skip guaranteed zero blocks after the decimal point.
5. `is_lowest_block()` uses `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the sentinel offset to detect when all lower decimal blocks are zero.

The tables therefore influence the digit-generation path for finite floating-point formatting, but this header itself only supplies constants.

## State And Data Ownership

- All visible objects are `constexpr` and have static storage duration when included in a translation unit.
- The header owns no runtime state, performs no writes, and has no initialization logic beyond compile-time constant construction.
- Each 192-bit table entry is encoded as three `uint64_t` limbs. Consumers convert those entries into `UInt<MID_INT_SIZE>` values by assignment/construction.
- The constants are global rather than namespace-qualified in this header. They rely on include context and header guards to prevent duplicate declarations within a translation unit.
- Because these are header-defined `constexpr` variables, binary-size impact depends on compiler optimization, ODR-use patterns, and whether table mode is enabled.

## Dependencies

- Direct type dependencies:
  - `uint8_t`, `uint16_t`, and `uint64_t` from LLVM libc's `hdr/stdint_proxy.h`.
  - `size_t` from `<stddef.h>`.
- Build dependency:
  - `sources/llvm-project/libc/src/__support/CMakeLists.txt` lists `ryu_constants.h` among support headers.
- Main source dependency:
  - `sources/llvm-project/libc/src/__support/float_to_string.h` conditionally includes this header and consumes every visible table family in normal Ryu table mode.
- Algorithmic dependency:
  - The table layout is coupled to the Ryu Printf implementation in `float_to_string.h`: block size 9 decimal digits, exponent bucket size 16, 192-bit intermediate products, and `TABLE_SHIFT_CONST` 120 must agree with the formulas used by `get_positive_block()` and `get_negative_block()`.
- Alternative configuration dependency:
  - If `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is set, `float_to_string.h` uses `ryu_long_double_constants.h` instead.
  - If `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` is set, `float_to_string.h` supplies fallback `IDX_SIZE` and `MID_INT_SIZE` constants and does not include this header.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong limb in `POW10_SPLIT` or `POW10_SPLIT_2` can produce incorrect decimal digits while preserving successful compilation.
- Offset arrays must match table sizes:
  - `POW10_OFFSET[63]` is `1188`, and the final positive table length is `1224`; consumers assume `POW10_OFFSET[idx] + block_index` stays inside `POW10_SPLIT`.
  - `POW10_OFFSET_2[68]` is the sentinel `3133`, matching the declared `POW10_SPLIT_2` length. Consumers use `POW10_OFFSET_2[idx + 1]` as an upper bound.
- `MIN_BLOCK_2` is tightly coupled to `POW10_OFFSET_2`. If a minimum block is too high, significant nonzero fractional blocks can be skipped; if too low, consumers may read the wrong table row or return nonzero digits for blocks that should be zero.
- `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE` must stay synchronized with `float_to_string.h`. Changing one constant without regenerating the tables and updating shift logic risks silent formatting regressions.
- The chunk boundary is inside an initializer. Lines 1-4354 alone are not a syntactically complete header; compilation depends on the continuation after this range.
- The file appears generated or generated-style. Manual edits are high-risk because correctness depends on broad mathematical table consistency rather than local readability.
- Table-mode binary size can be material. This header is intentionally bypassed by compile-time options for no-table or mega-long-double-table configurations, so consumers must preserve the conditional include behavior.

## Unresolved Cross-Chunk References

- Lines 4355-4402 complete the remaining 47 `POW10_SPLIT_2` entries and close the array initializer.
- Line 4404 closes the include guard. Without the tail range, this chunk is not a standalone valid header.
- The mathematical generation source for these constants is not visible in this chunk. Verifying table values requires either the generator, upstream source provenance, or independent recomputation from the Ryu Printf formulas.
- Runtime behavior, rounding, digit buffering, and formatting decisions are implemented in `float_to_string.h` and downstream libc printf/stdlib conversion code, not in this constants header.
- Whole-file assessment should merge this report with the tail chunk because the final table rows and header closure determine whether `POW10_SPLIT_2[3133][3]` is complete and syntactically valid.
