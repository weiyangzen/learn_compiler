# Chunk Research: chunk_ba1a94b88f62_0035

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 86273-88785

## Scope

This chunk is a contiguous data-only slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` table declared earlier in the same header at line 35960. It contains 2,513 initializer rows, each with five unsigned integer literals. There are no functions, classes, branches, macros, namespace transitions, or preprocessor conditionals inside the requested range.

The rows in this line range correspond to zero-based `POW10_SPLIT_2` entries 50312 through 52824, using the first table row at line 35961 as index 0. Cross-referencing `POW10_OFFSET_2` and `MIN_BLOCK_2` shows that this chunk spans:

- The tail of negative-exponent group `idx == 99`: table entries 50312-51099, equivalent to decimal block indexes 635-1422 because `POW10_OFFSET_2[99] == 50097` and `MIN_BLOCK_2[99] == 420`.
- All of negative-exponent group `idx == 100`: table entries 51100-52112, equivalent to block indexes 424-1436 because `POW10_OFFSET_2[100] == 51100` and `MIN_BLOCK_2[100] == 424`.
- The beginning/middle of group `idx == 101`: table entries 52113-52824, equivalent to block indexes 428-1139 because `POW10_OFFSET_2[101] == 52113` and `MIN_BLOCK_2[101] == 428`.

## APIs and Data Surface

The visible API surface is the backing storage for `POW10_SPLIT_2`. The table is included by `float_to_string.h` through `ryu_long_double_constants.h` and is read in the long-double floating-to-decimal conversion path when table mode is active.

Each row has type-compatible shape for `UInt<MID_INT_SIZE>` assignment in the consumer, with `MID_INT_SIZE` defined as `(256 + 64)`. The five `uint64_t` limbs encode precomputed scaled powers used by the Ryu long-double algorithm for negative exponents. This chunk does not expose named entries; access is positional through an index `p`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow is external:

- `FloatToString::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h` computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE == 128`.
- It rejects requests where `block_index < MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It returns zero if `p >= POW10_OFFSET_2[idx + 1]`; otherwise it loads `val = POW10_SPLIT_2[p]`.
- The selected five-limb value is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`is_lowest_block` repeats the same `p` computation against `POW10_OFFSET_2[idx + 1]` to decide whether later fractional blocks are known zero.

## State and Invariants

The chunk is immutable compile-time state. Correctness depends on positional invariants across three arrays:

- `POW10_OFFSET_2` must delimit the ranges in `POW10_SPLIT_2`.
- `MIN_BLOCK_2` must align each `idx` with the first nonzero decimal block represented in the table.
- Every row must contain exactly five limbs and remain in the same order.

Because this chunk starts and ends in the middle of logical `idx` ranges, it cannot be validated independently by syntax alone. Its first row is a continuation of group `idx == 99`, and its last row is not the end of group `idx == 101`.

## Dependencies

Direct dependencies visible from surrounding file context:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` from the same header.

External consumers visible from repository search:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, especially `get_negative_block` and `is_lowest_block`.

## Risks

The primary risk is silent numeric corruption. A changed literal, missing row, extra row, or reordered row would still compile if the table remains syntactically valid, but long-double formatting would return incorrect decimal digits for the affected negative-exponent/block combinations.

Boundary risks are cross-chunk: this chunk begins at table index 50312, after the start of the `idx == 99` range at index 50097, and ends at index 52824 before the end of the `idx == 101` range at index 53135. Off-by-one changes in adjacent chunks would shift all later lookups.

The table is large and unannotated, so manual review cannot derive the constants locally. Regeneration or comparison against an authoritative generator/test oracle is needed to prove literal correctness.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` and earlier rows are outside this chunk.
- The start of logical group `idx == 99` is outside this chunk.
- The end of logical group `idx == 101` is outside this chunk.
- The closing brace of `POW10_SPLIT_2` and the header guard close are outside this chunk.
- The generation method for these constants is not visible in this slice.
