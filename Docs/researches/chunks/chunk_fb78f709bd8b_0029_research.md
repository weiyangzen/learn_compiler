# Chunk Research: chunk_fb78f709bd8b_0029

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 71147-73669

## Scope

This chunk is a contiguous data-only slice inside:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table declaration begins at line 35960. Each line in this chunk is one `uint64_t[5]` initializer. The requested range therefore covers zero-based `POW10_SPLIT_2` table positions 35186 through 37708 inclusive, for 2523 entries.

The visible data starts at line 71147 with:

```c++
{11778121622071309696u, 283138992355883628u, 10766097743655466719u, 16381713531115920369u, 1321595u},
```

and ends at line 73669 with:

```c++
{16401704231853902243u, 7194126416927628225u, 10311783531993764147u, 1951892966218257568u, 3384099u},
```

## APIs And Data Shape

This chunk does not define functions, classes, macros, or callable APIs. Its public surface is its contribution to the `POW10_SPLIT_2` constant array, which is included through this support header by libc floating-point-to-string code.

The row type is fixed by the declaration as five 64-bit unsigned limbs. The rest of the file defines the companion constants:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`, matching the five 64-bit limbs in each row
- `POW10_OFFSET_2[130]`, used to map a negative exponent bucket to a contiguous subrange in `POW10_SPLIT_2`
- `MIN_BLOCK_2[130]`, used to skip leading zero decimal blocks for the same bucket

Using the table declaration line as the base, this chunk covers these `POW10_OFFSET_2` groups:

- `idx = 82`: table positions 35186-35398, the tail of bucket `[34565, 35399)`, decimal block range 968-1180 for this bucket.
- `idx = 83`: table positions 35399-36242, the full bucket `[35399, 36243)`, decimal block range 351-1194.
- `idx = 84`: table positions 36243-37096, the full bucket `[36243, 37097)`, decimal block range 355-1208.
- `idx = 85`: table positions 37097-37708, the beginning of bucket `[37097, 37961)`, decimal block range 360-971.

## Control Flow

There is no local control flow in this chunk. Runtime control flow reaches these rows through table-mode long double conversion in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is `FloatToString<...>::get_negative_block(int block_index)` for negative binary exponents:

1. Compute `idx = -exponent / IDX_SIZE`.
2. Return zero if `block_index < MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Return zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Load `val = POW10_SPLIT_2[p]`.
6. Use `val` in `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce a 9-digit decimal block.

The same offset/min-block relationship is used by `is_lowest_block(size_t negative_block_index)` and `zero_blocks_after_point()` to decide where fractional decimal blocks begin and end.

## State And Invariants

The data is immutable `constexpr` state. It is expected to be generated, not hand-maintained. The generator visible in `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` emits `POW10_SPLIT_2` with `MID_INT_SIZE // 64` limbs, which is five limbs for the long double configuration in this header.

Important invariants visible from this chunk and its surrounding declarations:

- Every row must contain exactly five unsigned integer literals.
- Row order is semantically significant because consumers address rows by computed offset, not by named key.
- `POW10_OFFSET_2` values must remain synchronized with the exact row counts emitted for each `idx` bucket.
- `MIN_BLOCK_2[idx]` must remain synchronized with the first meaningful decimal block represented by the bucket.
- The final limb can be much smaller than 64 bits in many rows; this is still part of the five-limb `UInt<MID_INT_SIZE>` representation, not a separate metadata field.

## Dependencies

This chunk depends on the surrounding header for its declaration, namespace/include context, and array syntax. It depends semantically on:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.
- The generated constants preceding this chunk, especially `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- `float_to_string.h`, which interprets `POW10_SPLIT_2[p]` as a precomputed reciprocal/power table for negative exponent decimal block extraction.
- `ryu_tablegen.py`, which documents and generates the table layout used by this header.

## Risks

The primary risk is silent numeric corruption. A single changed literal, missing row, extra row, or swapped row in this range would compile cleanly but cause incorrect decimal digits for a subset of long double values whose negative exponent bucket and requested block map into positions 35186-37708.

Boundary risk is higher than usual because the chunk starts and ends in the middle of `POW10_SPLIT_2`. The first line is not the start of bucket `idx = 82`, and the last line is not the end of bucket `idx = 85`. Any per-chunk review must avoid assuming local completeness.

The table is very large, so manual review is poor at detecting accidental edits. Validation should rely on regeneration/diffing against `ryu_tablegen.py` output and on float-to-string tests that exercise long double values with large negative effective exponents.

Conditional compilation also affects coverage. These rows are used in table mode; builds using `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-mega-table long double paths may bypass this exact data.

## Unresolved Cross-Chunk References

- The start of the `POW10_SPLIT_2` declaration is outside this chunk at line 35960.
- The preceding rows for `idx = 82`, positions 34565-35185, are outside this chunk.
- The remaining rows for `idx = 85`, positions 37709-37960, are outside this chunk.
- The closing brace of `POW10_SPLIT_2` and any following namespace/header closure are outside this chunk.
- Full correctness requires cross-checking `POW10_OFFSET_2[82..86]` and `MIN_BLOCK_2[82..85]` against adjacent chunks and generated output.
