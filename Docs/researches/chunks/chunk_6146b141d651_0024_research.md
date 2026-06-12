# Chunk Research: chunk_6146b141d651_0024

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 58518-61048

## Scope

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. It contains 2,531 table rows and no declarations outside the already-open array initializer. Each visible row is a five-limb `uint64_t` aggregate used as precomputed data for LLVM libc's long-double Ryu/float-to-string table mode.

The range starts at table entry `POW10_SPLIT_2[22558]` if entries are counted one-based, or index `22557` zero-based, and ends at one-based entry `25088`, zero-based index `25087`. The chunk is inside the negative-power-of-ten split table that begins at line 35960; it does not include the array declaration or the closing brace.

## APIs And Data Defined

No callable APIs, functions, classes, templates, macros, or new named objects are defined in this line range. The exported API surface is the surrounding header-level constant:

- `POW10_SPLIT_2[][5]`: an anonymous-length `constexpr uint64_t` table whose elements are five 64-bit limbs.

The chunk contributes data entries to that table only. Representative rows show several expected limb shapes:

- Rows with leading zero limbs, such as the opening sequence `{0u, 0u, ...}`, where only higher limbs carry meaningful split-table data.
- Rows with all five limbs populated, which make up most of the chunk.
- Rows whose fifth limb is a relatively small integer, commonly below four million, matching the bounded high limb of a 320-bit split value.

The table is coordinated with header constants defined outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

For this chunk's zero-based `POW10_SPLIT_2` positions, `POW10_OFFSET_2` maps the visible data into negative-exponent table groups roughly spanning `idx` 65 through `idx` 69. The first visible table index belongs to a group that began before this chunk, and the final visible index belongs to a group that continues after this chunk.

## Control Flow

There is no direct control flow in this chunk: no branches, loops, calls, or conditionals appear in the requested lines.

The relevant external lookup flow is in `sources/llvm-project/libc/src/__support/float_to_string.h`, in table mode for negative binary exponents:

1. `get_negative_block` computes `idx = -exponent / IDX_SIZE`.
2. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]`.
6. It multiplies and shifts the mantissa with `mul_shift_mod_1e9(mantissa, val, shift_amount)`.

The companion `is_lowest_block` and `zero_blocks_after_point` helpers also use `POW10_OFFSET_2` and `MIN_BLOCK_2` to decide whether later decimal blocks are all zero and how many leading zero blocks follow the decimal point.

## State And Side Effects

The chunk itself has no mutable state and no runtime side effects. It contributes compile-time constant data in a header guarded by `LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H`.

When included by float-to-string code, these rows become part of the immutable state used to format long double values. Any single literal participates in deterministic decimal digit extraction for a specific negative-exponent/block range. Because the table is `constexpr`, consumers can use it in constant-evaluable code paths where the surrounding template and build configuration allow.

The data is precision-sensitive. Each row's five limbs together represent one precomputed multi-limb integer; the semantics are not independently visible from this chunk and are defined by the generator/math that produced the full table.

## Dependencies

This chunk depends on declarations and surrounding data outside the requested range:

- The array declaration at line 35960: `constexpr uint64_t POW10_SPLIT_2[][5] = {`.
- `hdr/stdint_proxy.h` and `<stddef.h>` for fixed-width integer and size types.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which map exponent/block groups to ranges inside `POW10_SPLIT_2`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE`, which must agree with the table generation parameters.
- `float_to_string.h`, especially negative-exponent table-mode logic that indexes this table and consumes rows as `UInt<MID_INT_SIZE>` values.

The table shape mirrors `sources/llvm-project/libc/src/__support/ryu_constants.h` for smaller floating-point formats, but this long-double table uses five 64-bit limbs and a larger `IDX_SIZE`.

## Risks And Invariants

- The chunk begins and ends inside an array initializer, so it cannot be understood or validated as standalone C++ syntax.
- Off-by-one errors in row numbering are high risk. The visible range corresponds to `POW10_SPLIT_2` zero-based indices 22557-25087, while external comments or scripts may count table entries one-based.
- `POW10_OFFSET_2` boundaries do not align with this chunk. The first visible group starts before line 58518, and the last visible group continues after line 61048.
- Every row must contain exactly five unsigned integer literals. Changing the limb count would break aggregate initialization and the expected `UInt<MID_INT_SIZE>` width.
- Numeric literal corruption can compile successfully while producing incorrect decimal output for only a narrow long-double exponent/block range, making defects hard to detect with casual tests.
- The table-mode code assumes `p` is guarded by `POW10_OFFSET_2[idx + 1]`. Any mismatch between offsets, `MIN_BLOCK_2`, and the physical table length risks out-of-bounds access or incorrect zero-block decisions.
- The first visible rows have zero leading limbs by design. These should not be treated as redundant padding without checking the generator and offset mapping.
- Build configurations using `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` may bypass this table in some paths, so coverage needs to exercise table mode specifically.

## Unresolved Cross-Chunk References

- The array declaration and earlier `POW10_SPLIT_2` rows are outside this chunk; they are needed to confirm complete table ownership, indexing origin, and exact group starts.
- The previous chunk contains the beginning of the `idx` 65 table group that this chunk enters partway through.
- The next chunk contains the continuation of the `idx` 69 table group after zero-based index 25087.
- The closing brace and any later declarations in `ryu_long_double_constants.h` are outside this chunk.
- The generator or source of truth for these precomputed constants is not visible here, so the mathematical meaning of individual five-limb rows cannot be independently derived from this chunk alone.
- Tests or call sites that exercise the affected long-double exponent ranges are outside this file and are needed to verify behavior for this slice.
