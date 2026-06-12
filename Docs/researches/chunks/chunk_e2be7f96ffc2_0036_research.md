# Chunk Research: chunk_e2be7f96ffc2_0036

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 88786-91309

## Scope

This chunk is a data-only slice of LLVM libc's generated-looking Ryu long-double constants header. It sits inside the declaration:

`constexpr uint64_t POW10_SPLIT_2[][5] = { ... };`

The requested lines contain 2,524 table rows. Each row is a five-limb `uint64_t` initializer used as a precomputed multiword power-of-10 related value for long-double decimal conversion. There are no functions, classes, templates, conditionals, loops, macros, namespace declarations, or include directives in this range.

The chunk starts at `POW10_SPLIT_2` zero-based entry 52825 and ends at entry 55348. It is not aligned to the beginning or end of the table, so both neighboring chunks are required for a complete table view.

## APIs And Data Defined

- The visible API surface is a contiguous part of the `POW10_SPLIT_2` constant array.
- Each visible element has exactly five unsigned integer literals, matching the array type `uint64_t[][5]`.
- The values are anonymous table entries; no per-row names, comments, semantic tags, or generated indexes are present in this slice.
- The table is declared `constexpr`, so callers can use it in constant-evaluation-capable code paths and compilers can place it in read-only storage.
- The rows are consumed indirectly by index arithmetic against `POW10_OFFSET_2` and `MIN_BLOCK_2`; this chunk alone does not define which decimal exponent/block each row represents.

The file-level constants visible outside this chunk establish the shape of the data:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

For this chunk's row indexes, `POW10_OFFSET_2` sections overlap as follows:

- `idx 101`: offset range 52113-53135, visible overlap 52825-53135.
- `idx 102`: offset range 53136-54168, fully visible.
- `idx 103`: offset range 54169-55211, fully visible.
- `idx 104`: offset range 55212-56264, visible overlap 55212-55348.

## Control Flow

There is no local runtime control flow. The effective consumer flow is table-driven and occurs in `sources/llvm-project/libc/src/__support/float_to_string.h` when table mode is enabled:

1. `FloatToString<T>::get_negative_block` handles negative binary exponents for floating-point values.
2. It computes `idx = -exponent / IDX_SIZE`, where `IDX_SIZE` is 128.
3. It returns zero early when the requested decimal block is below `MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
6. Otherwise it loads `val = POW10_SPLIT_2[p]`.
7. It combines the table value with the mantissa using `internal::mul_shift_mod_1e9`.

`FloatToString<T>::is_lowest_block` uses the same `POW10_OFFSET_2`/`MIN_BLOCK_2` indexing pattern to decide whether all lower decimal blocks are zero. This chunk therefore participates in both digit extraction and block-boundary decisions for negative-exponent long-double formatting.

## State Model

- The chunk defines immutable compile-time state, not mutable program state.
- The data represents precomputed 320-bit values split across five 64-bit limbs, matching `MID_INT_SIZE = 256 + 64`.
- The table entries are addressed by a derived flat index `p`; the logical grouping comes from `POW10_OFFSET_2`, not from syntax in this chunk.
- The row order is semantically significant. Inserting, deleting, or reordering a single row shifts every subsequent flat index and breaks offset-table lookup.
- Numeric fidelity is the central invariant: every limb value is part of a precomputed arithmetic constant used to produce decimal digit blocks.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for file-level size constants.
- `float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- Table-mode long-double conversion depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `UInt<MID_INT_SIZE>`, and `internal::mul_shift_mod_1e9`.
- Runtime printf-style formatting paths reach this data through `FloatToString<T>` and the libc printf floating decimal converter stack.
- Alternative calculation modes guarded by `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table options can bypass direct use of this table.

## Risks

- A single incorrect literal can create wrong decimal digits for a narrow range of long-double values and may be difficult to catch without exhaustive or targeted conversion tests.
- Boundary errors are high risk because this chunk begins and ends in the middle of `POW10_SPLIT_2`; row count and order must remain synchronized with adjacent chunks.
- Offset-table consistency is critical. The visible rows overlap `POW10_OFFSET_2` groups 101 through 104, so any mismatch between these row positions and `POW10_OFFSET_2` will cause wrong table values or premature zero-block decisions.
- The array has an inferred first dimension. The compiler checks that each row has five elements, but it does not check that the total row count matches the last offset value or the generator's intended table size.
- The values use `u` suffixes with literals that can exceed 32 bits. In C++ this is still valid when the value fits an unsigned integer type, but generated literals must remain within `uint64_t`.
- Manual edits are especially brittle because the table has no inline comments, checksums, or row indexes to expose accidental row movement.
- Because this data is selected by long-double configuration, platform differences such as x86 80-bit versus IEEE binary128 long double affect which tests exercise the table.

## Unresolved Cross-Chunk References

- Previous chunks contain the declaration of `POW10_SPLIT_2`, its first 52825 rows, and the start of `idx 101`'s offset range. They are required to verify the flat index leading into line 88786.
- The current chunk starts partway through the `POW10_OFFSET_2[101]` range; entries 52113-52824 are outside this report.
- The current chunk ends partway through the `POW10_OFFSET_2[104]` range; entries 55349-56264 are outside this report.
- Later chunks contain the rest of `POW10_SPLIT_2`, the closing brace of the array, and the header guard close at the end of the file.
- The generator or source-of-truth for these constants is not visible in this chunk. Final per-file research should identify how the constants are produced and whether any validation tests compare table-mode formatting against calculation-mode formatting.
