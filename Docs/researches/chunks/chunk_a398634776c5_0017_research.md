# Chunk Research: chunk_a398634776c5_0017

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 40697-43262

## Overview

This chunk is a contiguous middle slice of the generated-looking Ryu long-double decimal conversion table `POW10_SPLIT_2[][5]`. The enclosing declaration begins at line 35960:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

Every visible source line in this chunk is one initializer row containing five unsigned integer literals. There are no functions, branches, type definitions, namespace changes, preprocessor directives, or closing braces in the requested range.

Because the first `POW10_SPLIT_2` row is on line 35961, this line range corresponds to table indices `4736` through `7301` inclusive. The chunk starts in the middle of one `POW10_OFFSET_2` segment and ends in the middle of another.

## APIs And Data

- `POW10_SPLIT_2[][5]`: compile-time `uint64_t` table used for negative-exponent long-double decimal block generation when the mega long-double table path is enabled.
- Each row is a 5-limb unsigned integer representation consumed as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is defined earlier as `256 + 64`.
- This chunk contains only anonymous table rows. External users do not address these literals by symbol; they compute an index `p` into `POW10_SPLIT_2`.
- Relevant constants outside this chunk:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`

The table-index span maps to these `POW10_OFFSET_2` sections:

- Starts at `p = 4736`, inside section `idx = 29`, whose offset is `4582`.
- Covers complete sections `idx = 30` through `idx = 35`.
- Ends at `p = 7301`, inside section `idx = 36`, whose offset is `6941`; section `idx = 37` starts at offset `7318`.

## Control Flow

There is no executable control flow in this header slice. Runtime/control behavior is in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is `FloatToString<T>::get_negative_block(int block_index)`. In table mode it:

1. Computes `idx = -exponent / IDX_SIZE`.
2. Returns zero when `block_index < MIN_BLOCK_2[idx]`.
3. Computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Loads `val = POW10_SPLIT_2[p]`.
6. Calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`FloatToString<T>::is_lowest_block(size_t negative_block_index)` uses the same offset arithmetic to decide whether all remaining digits after a negative decimal block are zero.

## State And Invariants

- The state in this chunk is immutable compile-time data.
- The row order is semantically significant because consumers index by `POW10_OFFSET_2`, `MIN_BLOCK_2`, and block number.
- Each initializer must have exactly five `uint64_t`-compatible values. Changing row width would break assignment into the expected multi-limb integer type.
- Zero-leading rows are meaningful; they are part of the limb representation and must not be normalized away by hand.
- The chunk does not expose row count metadata locally; correctness depends on the declaration and offsets from earlier lines and the continuation after line 43262.

## Dependencies

- Header dependencies visible near the top of the file: `hdr/stdint_proxy.h` for fixed-width integer aliases and `<stddef.h>` for `size_t`.
- Build dependency: `src/__support/CMakeLists.txt` lists `ryu_long_double_constants.h`.
- Feature dependency: `float_to_string.h` includes this header under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- Consumer dependency: `float_to_string.h` table-mode long-double formatting reads `POW10_SPLIT_2[p]` for negative binary exponents and uses `TABLE_SHIFT_CONST` in the shift calculation.

## Risks

- Off-by-one errors are the main risk. This chunk begins at table index `4736`, not at a segment boundary, and ends at `7301`, before the `idx = 37` segment at offset `7318`.
- A single altered literal would silently corrupt decimal output for the corresponding long-double exponent/block combinations.
- Removing or reordering rows would desynchronize `POW10_OFFSET_2` from `POW10_SPLIT_2`, causing wrong block values or out-of-bounds reads.
- The data appears generated. Manual edits are high risk unless they are backed by the table generator or independent verification against Ryu expected values.
- This chunk is not self-validating: array size is inferred, not declared explicitly, so compile-time shape errors may be caught, but semantic offset/table mismatches may only appear in formatting tests.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT_2` declaration and rows `0` through `4735` are before this chunk.
- Rows after `7301`, including the rest of `idx = 36`, all later sections, the closing brace, and the include guard close, are after this chunk.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which define the segment boundaries and block-index mapping for this chunk, are earlier in the file.
- The table-generation source or script is not visible in this chunk, so the mathematical provenance of the constants is unresolved here.
- Consumer behavior in `float_to_string.h` determines the exact long-double values that reach these rows; this chunk only exposes the data used after indexing.
