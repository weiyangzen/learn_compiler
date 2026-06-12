# Chunk Research: chunk_8ab9727d2e7f_0031

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 76195-78717

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. It contains only initializer rows, each with five unsigned integer limbs:

```cpp
{limb0, limb1, limb2, limb3, limb4},
```

There are no declarations, functions, branches, macros, namespaces, or comments introduced inside this exact range. The surrounding file defines the table and companion indexing metadata used by LLVM libc's Ryu-based long double formatting path.

## APIs and Data Contract

Visible API surface in this chunk:

- No callable APIs are defined here.
- The chunk contributes rows to `POW10_SPLIT_2`, declared earlier as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Each row is intended to initialize a 320-bit intermediate value because the file defines `MID_INT_SIZE = (256 + 64)`, and the consumer stores selected rows into `UInt<MID_INT_SIZE>`.

The row positions matter more than the row values' local names because the table is accessed by computed index `p`, not by symbolic constants. With the first `POW10_SPLIT_2` initializer at line 35961, this chunk covers table indices:

- `p = 40234` through `p = 42756`, inclusive.
- This is 2523 rows.

Relative to `POW10_OFFSET_2`, the chunk spans:

- Suffix of `idx = 88`: table indices `40234-40612`.
- All of `idx = 89`: table indices `40613-41515`.
- All of `idx = 90`: table indices `41516-42429`.
- Prefix of `idx = 91`: table indices `42430-42756`.

The complete buckets for these nearby indices are defined by `POW10_OFFSET_2` as:

- `POW10_OFFSET_2[88] = 39719`, next offset `40613`.
- `POW10_OFFSET_2[89] = 40613`, next offset `41516`.
- `POW10_OFFSET_2[90] = 41516`, next offset `42430`.
- `POW10_OFFSET_2[91] = 42430`, next offset `43354`.

## Control Flow

This chunk has no local control flow. It participates in control flow only through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For negative binary exponents in table mode, `FloatToString::get_negative_block` computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
```

Then it returns zero before table access when:

- `block_index < MIN_BLOCK_2[idx]`, meaning the requested decimal block is known zero.
- `p >= POW10_OFFSET_2[idx + 1]`, meaning blocks after the represented range are known zero.

Otherwise, it loads:

```cpp
val = POW10_SPLIT_2[p];
```

and passes `val` to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`is_lowest_block` uses the same `POW10_OFFSET_2`/`MIN_BLOCK_2` relationship to decide whether all later negative decimal blocks are zero.

## State and Invariants

The table is immutable compile-time state. Correctness depends on these invariants:

- Every row has exactly five `uint64_t`-sized initializer values.
- Row order is semantically significant and must match `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- The total number of `POW10_SPLIT_2` rows must cover every offset interval referenced by `POW10_OFFSET_2`.
- `IDX_SIZE` is 128 in this long double constants header, so `idx` buckets represent exponent groups of 128.
- `TABLE_SHIFT_CONST` is 120 and must remain consistent with the generated values in this table and with the shift calculation in `float_to_string.h`.

Within this chunk, there are no mutable variables, caches, side effects, allocation, I/O, or error handling.

## Dependencies

Direct file-level dependencies visible from the surrounding header:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.

Consumer dependencies visible outside this chunk:

- `float_to_string.h` includes this header.
- `UInt<MID_INT_SIZE>` accepts the five-limb row as a large integer value.
- `internal::mul_shift_mod_1e9` consumes the selected table value to compute a base-1e9 decimal block.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` determine which rows in this chunk are reachable for each negative-exponent bucket.

## Risks

- Off-by-one errors in generated offsets would select the wrong row because `POW10_SPLIT_2` has no self-describing keys.
- Any insertion, deletion, or reordering inside this chunk would silently corrupt decimal conversion for the affected exponent/block ranges unless all offsets were regenerated together.
- A single mistyped limb can cause incorrect long double string conversion only for narrow numeric ranges, making failures hard to detect without targeted formatting tests.
- The table relies on compile-time initialization into a 320-bit internal integer; changing `MID_INT_SIZE`, `TABLE_SHIFT_CONST`, or the consumer's limb interpretation without regenerating the table would break the contract.
- The chunk starts and ends mid-bucket for `idx = 88` and `idx = 91`, so full correctness for those buckets depends on neighboring chunks.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` appears before this chunk, at line 35960.
- `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` are defined near the top of the file, outside this chunk.
- The remainder of bucket `idx = 88` before `p = 40234` is in an earlier chunk.
- The remainder of bucket `idx = 91` after `p = 42756` is in a later chunk.
- The consuming logic is in `sources/llvm-project/libc/src/__support/float_to_string.h`, especially negative-block table lookup and lowest-block detection.
