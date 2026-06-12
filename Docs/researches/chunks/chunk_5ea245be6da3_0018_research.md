# Chunk Research: chunk_5ea245be6da3_0018

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 43263-45828

## Scope

This chunk is a contiguous initializer slice inside the generated-style `constexpr uint64_t POW10_SPLIT_2[][5]` table, whose declaration starts at line 35960. The table belongs to LLVM libc's Ryu/float-to-decimal support for long double conversion.

The requested range contains no declarations, functions, macros, conditionals, namespaces, or comments. It is pure compile-time data: 2,566 rows, each row made of five unsigned 64-bit integer literals. The slice starts mid-table at line 43263 and ends mid-table at line 45828, so both its semantic beginning and ending depend on adjacent chunks.

## APIs and Data Surface

The exposed API surface is the `POW10_SPLIT_2` constant table. Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 }
```

The consumer treats each row as a `UInt<MID_INT_SIZE>` value, where this header defines `MID_INT_SIZE` as `256 + 64`, matching the five 64-bit limbs. The table is used with:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

Within this chunk, the table-relative row index range is approximately `p = 7302..9867` because `POW10_SPLIT_2` row 0 begins at line 35961. Mapping that through the visible `POW10_OFFSET_2` boundaries, the slice covers the tail of exponent bucket `idx = 36`, all of buckets `idx = 37..42`, and the beginning of bucket `idx = 43`:

- `idx 36`: rows `7302..7317`, partial bucket; `MIN_BLOCK_2[36] = 150`
- `idx 37`: rows `7318..7704`; `MIN_BLOCK_2[37] = 154`
- `idx 38`: rows `7705..8101`; `MIN_BLOCK_2[38] = 158`
- `idx 39`: rows `8102..8507`; `MIN_BLOCK_2[39] = 163`
- `idx 40`: rows `8508..8924`; `MIN_BLOCK_2[40] = 167`
- `idx 41`: rows `8925..9351`; `MIN_BLOCK_2[41] = 171`
- `idx 42`: rows `9352..9787`; `MIN_BLOCK_2[42] = 176`
- `idx 43`: rows `9788..9867`, partial bucket; `MIN_BLOCK_2[43] = 180`

The numeric rows include many leading-zero patterns at bucket boundaries, for example entries whose first one, two, or three limbs are `0u`. Those are still meaningful table records and are not sparse omissions; the offset arrays decide which rows are addressable for a requested decimal block.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is supplied by `sources/llvm-project/libc/src/__support/float_to_string.h`.

For the generic `FloatToString<T>` table-mode negative-block path:

1. `get_negative_block(block_index)` runs only when the adjusted binary exponent is negative.
2. It computes `idx = -exponent / IDX_SIZE`.
3. It rejects blocks before the first non-zero decimal block with `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It rejects blocks beyond the bucket with `p >= POW10_OFFSET_2[idx + 1]`.
6. It loads `val = POW10_SPLIT_2[p]`.
7. It computes `shift_amount = TABLE_SHIFT_CONST + (-exponent - pos_exp)`.
8. It calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce the requested 9-digit decimal block.

The table is also referenced by helper routines that use the same `POW10_OFFSET_2`/`MIN_BLOCK_2` indexing scheme to decide whether a negative decimal block is known-zero or the lowest non-zero block.

## State Represented

The chunk represents precomputed split powers needed to render binary floating-point values into base-10 digit blocks. It is immutable compile-time state, not mutable program state.

Conceptually, each five-limb row stores a scaled 320-bit reciprocal/power-of-ten-related multiplier for a specific `(idx, decimal block)` pair in the negative-exponent side of conversion. The exact mathematical generation formula is outside this chunk, but the visible consumer shows that the row is multiplied by the long double mantissa and shifted to isolate one `1e9` digit block.

The state is partitioned by coarse exponent buckets of size 128 (`IDX_SIZE`). `POW10_OFFSET_2` gives each bucket's first row in `POW10_SPLIT_2`; `MIN_BLOCK_2` gives the first decimal block in that bucket that can be non-zero. This chunk is a middle section of that bucketed data.

## Dependencies

Direct compile-time dependencies visible in this file:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`.
- `<stddef.h>` for `size_t`.
- The surrounding constants in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

Runtime/algorithmic dependencies are outside this header:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long double table mode.
- `FloatToString<T>::get_negative_block`, `is_lowest_block`, and `zero_blocks_after_point` depend on `POW10_SPLIT_2` staying aligned with `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- `internal::mul_shift_mod_1e9` consumes the selected row as a multi-limb integer multiplier.
- `fputil::FPBits<T>` supplies the explicit exponent and mantissa that determine the table bucket and shift amount.
- Build selection macros affect whether this table is used. Integer-calculation or dyadic-float modes can compute replacement values instead of loading from `POW10_SPLIT_2`; table mode relies on these rows.

## Risks and Edge Cases

- Boundary incompleteness: line 43263 starts after the beginning of `POW10_SPLIT_2` and after the beginning of bucket `idx = 36`; line 45828 stops inside bucket `idx = 43`.
- Offset alignment risk: any insertion, deletion, or reordering of rows in this chunk would silently corrupt every later `POW10_OFFSET_2` lookup unless the offset table were regenerated consistently.
- Numeric integrity risk: the literals are opaque generated constants. A single wrong digit or limb can compile cleanly and only appear as incorrect decimal output for a narrow long double exponent/block range.
- Width assumptions: every row must remain five `uint64_t` limbs to match `UInt<MID_INT_SIZE>` and the `POW10_SPLIT_2[][5]` declaration. Shorter or wider rows would either fail compilation or change the intended multiplier layout.
- Leading-zero rows are valid: rows with leading `0u` limbs must not be treated as missing data or removed by cleanup tooling.
- Bucket-edge behavior is sensitive: the rows around `p = 7317/7318`, `7704/7705`, `8101/8102`, `8507/8508`, `8924/8925`, `9351/9352`, and `9787/9788` line up exactly with `POW10_OFFSET_2` bucket transitions.
- Table-mode coverage depends on compile options. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table options are selected, this chunk may be compiled but not used on the hot conversion path.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2[][5]` begins at line 35960, far before this chunk.
- The start of bucket `idx = 36` is before this range at row `p = 6941`; this chunk only covers its rows `p = 7302..7317`.
- Bucket `idx = 43` continues after this range through row `p = 10233`; this chunk only covers its rows `p = 9788..9867`.
- Earlier constants `POW10_OFFSET_2` and `MIN_BLOCK_2` define the indexing contract but are outside the requested line range.
- The mathematical generator or provenance for the `POW10_SPLIT_2` values is not visible in this chunk.
- `float_to_string.h` supplies all executable behavior for selecting and using these rows; this header slice alone does not show call sites, conversion formatting policy, or tests.
