# Chunk Research: chunk_78af6a586067_0047

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 116435-118947

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The table declaration starts earlier in the same source file at line 35960 and ends later at line 120476, so this chunk contains data rows only. It does not introduce declarations, functions, types, macros, namespace changes, include directives, or closing delimiters.

The chunk covers 2,513 initializer rows. Because `POW10_SPLIT_2` row 0 appears on line 35961, this line range maps to table indices 80474 through 82986 inclusive.

## API Surface

Visible API contribution:

- Extends `POW10_SPLIT_2`, a header-level `constexpr uint64_t` two-dimensional array with five 64-bit limbs per row.
- Each row has the shape `{limb0, limb1, limb2, limb3, limb4}` and is consumed as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is `(256 + 64)`.
- The table participates in long-double decimal conversion table mode through `float_to_string.h`, specifically when table mode is enabled rather than `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE`.

No callable API is defined in this chunk. Its behavior is entirely by positional lookup.

## Control Flow

There is no executable control flow in the chunk itself. Runtime/constexpr control flow reaches these rows from `FloatToString::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h`:

- For a negative binary exponent, `idx = -exponent / IDX_SIZE`.
- `IDX_SIZE` is 128 for this long-double constants header.
- `block_index` values below `MIN_BLOCK_2[idx]` return zero before touching this table.
- The row offset is computed as `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- If `p >= POW10_OFFSET_2[idx + 1]`, the requested block is past the table-backed nonzero range and returns zero.
- Otherwise `POW10_SPLIT_2[p]` is loaded and passed to `mul_shift_mod_1e9(mantissa, val, shift_amount)`.

For this chunk's table-index range:

- Indices 80474-80669 are the tail of `POW10_OFFSET_2` bucket `idx = 125`, whose range is 79409-80669.
- Indices 80670-81941 cover all of bucket `idx = 126`, whose range is 80670-81941.
- Indices 81942-82986 cover the start of bucket `idx = 127`, whose full range is 81942-83223 and continues after this chunk.

These buckets correspond to negative exponent groups selected by `-exponent / 128`, so they are reached for very small long-double values with negative binary exponents in the approximate ranges `-16000..-16127`, `-16128..-16255`, and `-16256..-16383`.

## State And Data

The chunk is immutable compile-time state. It contains precomputed split powers/reciprocals used to produce decimal digit blocks after the decimal point.

Important structural properties visible in this chunk:

- All rows contain exactly five unsigned integer literals with `u` suffixes.
- Most limbs use full-width 64-bit values; the fifth limb is often much smaller, matching a 320-bit table representation with high unused bits in the top limb.
- Some rows contain zero-valued leading limbs in nearby table regions, but this chunk is dominated by nonzero five-limb rows. Any zeros must be preserved because limb position is significant.
- The final row in this chunk is `{12861238105387496719u, 10477631071091732789u, 10057296196682930438u, 12001939743992619893u, 3679086u},` and bucket `idx = 127` continues in the next chunk.

## Dependencies

Direct dependencies visible from the surrounding file:

- `hdr/stdint_proxy.h` supplies fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `MID_INT_SIZE = 320` define the table interpretation used by consumers.
- `POW10_OFFSET_2[130]` provides bucket start offsets into `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]` maps negative exponent buckets to their first nonzero decimal block.

External consumer dependencies:

- `float_to_string.h` loads `POW10_SPLIT_2[p]` for negative exponent table-mode digit generation.
- `UInt<MID_INT_SIZE>` must accept construction/assignment from a five-limb `uint64_t` row.
- `mul_shift_mod_1e9` depends on the row encoding and `TABLE_SHIFT_CONST` to recover the requested base-1e9 decimal block.

## Risks

- Positional integrity is critical. Adding, removing, reordering, or duplicating any row would shift all subsequent `POW10_OFFSET_2` lookups and silently corrupt decimal conversion.
- Literal transcription errors are high impact and hard to notice locally because the file is generated-style numeric data with no semantic names per row.
- The chunk boundary splits bucket `idx = 127`; validation of that bucket requires the following chunk.
- The first line of the chunk starts mid-array and mid-bucket. Validation of bucket `idx = 125` requires preceding rows before index 80474.
- The table relies on compile-time array shape and aggregate initialization. A malformed row count or limb count would likely produce compile failures, but a valid wrong value would only appear as incorrect long-double formatting for narrow exponent/block combinations.

## Unresolved Cross-Chunk References

- The declaration and opening context of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The closing delimiter of `POW10_SPLIT_2` is outside this chunk at line 120476.
- Bucket `idx = 125` starts before this chunk at table index 79409.
- Bucket `idx = 127` continues after this chunk through table index 83223.
- Full correctness depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the consumer logic in `float_to_string.h`, all outside the requested line range.
