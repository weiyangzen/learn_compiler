# Chunk Research: chunk_5b0efb9fe7b1_0039

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 96333-98854

## Scope

This chunk is a contiguous segment of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. The table declaration begins earlier at line 35960, and this chunk contains 2,522 five-limb unsigned integer rows. It does not introduce functions, classes, macros, namespaces, branches, or comments; every line is table data.

Within `POW10_SPLIT_2`, the first row of this chunk corresponds to table index `p = 96333 - 35961 = 60372`, and the last row corresponds to `p = 98854 - 35961 = 62893`, because the first table entry is on line 35961. Using `POW10_OFFSET_2`, this range covers:

- Tail of `idx=108`: `p=60372..60574`, relative entries `890..1092`, decimal block indexes `1348..1550`.
- Full `idx=109`: `p=60575..61677`, decimal block indexes `462..1564`.
- Full `idx=110`: `p=61678..62789`, decimal block indexes `467..1578`.
- Start of `idx=111`: `p=62790..62893`, decimal block indexes `471..574`.

## APIs And Data Shape

The visible API surface is the global header-level constant `POW10_SPLIT_2`, declared as `constexpr uint64_t[][5]`. Each row is a five-word little multi-precision value consumed as a `UInt<MID_INT_SIZE>` value, where this long-double constants header sets `MID_INT_SIZE` to `256 + 64`. The rows are unsigned integer literals with a `u` suffix and are therefore compile-time data only.

This chunk depends on the table layout established outside the line range:

- `TABLE_SHIFT_CONST = 120` defines the shift used with table-mode multiplication.
- `IDX_SIZE = 128` groups binary exponents into offset buckets.
- `POW10_OFFSET_2[130]` maps each negative-exponent bucket to a start index in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]` maps the same bucket to the first non-zero decimal block stored in the table.

No direct API is callable from this chunk. The table is indirectly used by `sources/llvm-project/libc/src/__support/float_to_string.h` in table mode.

## Control Flow

There is no local control flow in this chunk. Runtime flow occurs in `FloatToString::get_negative_block` in `float_to_string.h`: for a negative binary exponent, it computes `idx = -exponent / IDX_SIZE`, returns zero for blocks before `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, returns zero if `p >= POW10_OFFSET_2[idx + 1]`, and otherwise loads `val = POW10_SPLIT_2[p]`.

The loaded row is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` with `shift_amount = TABLE_SHIFT_CONST + (-exponent - pos_exp)`, where `pos_exp = idx * IDX_SIZE`. As a result, each row in this chunk supplies one cached power/scaling value for extracting a 9-digit decimal block from a long-double mantissa.

`float_to_string.h` also uses the same offset table in `is_lowest_block`, where `p >= POW10_OFFSET_2[idx + 1]` determines whether all remaining digits after the requested negative block are zero. `zero_blocks_after_point` uses `MIN_BLOCK_2` for the number of leading zero blocks after the decimal point.

## State And Invariants

The state represented here is immutable compile-time numeric data. Correctness depends on positional invariants rather than local names:

- Every row must contain exactly five `uint64_t`-compatible limbs.
- The row order must match `POW10_OFFSET_2` and `MIN_BLOCK_2`; consumers perform raw index arithmetic and do not validate row contents.
- Rows with leading zero limbs are meaningful and occur throughout the chunk. This slice includes multiple low-significance-zero regions, such as the run beginning around line 96514 and ending before line 96536, followed immediately by small low-limb rows. These are data transitions, not padding.
- The final limb is often much smaller than 64 bits, but still occupies a full `uint64_t` slot because the table is fixed-width.

## Dependencies

Header dependencies visible for the whole file are `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`. Runtime consumers depend on `UInt`, `mul_shift_mod_1e9`, exponent grouping helpers, and compile-time configuration in `float_to_string.h`.

This chunk is active only for the default table-backed conversion path. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` selects a calculation path, `POW10_SPLIT_2` is bypassed for the corresponding operations.

## Risks

The main risk is silent numeric corruption. A single changed literal, reordered row, missing row, or added row would compile successfully but shift every subsequent `p` lookup and produce incorrect decimal digits for affected long-double values.

Boundary risk is cross-chunk. This chunk starts and ends mid-table, not at a declaration or bucket boundary. Its first rows continue `idx=108` data from the previous chunk, and its final rows are only the beginning of `idx=111`; validation requires neighboring chunks and the full `POW10_OFFSET_2`/`MIN_BLOCK_2` arrays.

There is also size and portability risk. The file is extremely large, and every row is included through a header `constexpr` initializer. Tooling that rewrites or formats this file could accidentally normalize suffixes, wrap rows, or disturb initializer commas. The values rely on `uint64_t` width and on the consumer interpreting the five limbs consistently.

## Unresolved Cross-Chunk References

- The table declaration, opening brace, and prior `POW10_SPLIT_2` entries are outside this chunk.
- The remainder of `idx=111` and all later table entries are outside this chunk.
- The closing brace and include guard are outside this chunk.
- The generator or provenance for these constants is not visible here; verifying the numeric values requires external generation logic or comparison against upstream LLVM libc data.
- The inclusion decision between this long-double constants header and the smaller `ryu_constants.h` is controlled outside this chunk.
