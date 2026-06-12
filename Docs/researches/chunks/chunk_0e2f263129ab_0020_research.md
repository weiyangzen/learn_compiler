# Chunk Research: chunk_0e2f263129ab_0020

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 48372-50915

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer declared earlier in the same header. It contains 2,544 table rows, all five-limb unsigned integer literals, covering `POW10_SPLIT_2` entries approximately `p = 12411..14954` because the first row of `POW10_SPLIT_2` is at line 35961.

Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The first four limbs are full `uint64_t` words and the fifth limb is a smaller high limb. The values are precomputed decimal-power split constants for long-double float-to-string conversion.

## APIs And Data Contracts

The visible API contribution is data-only:

- `POW10_SPLIT_2[][5]`: a compile-time lookup table of 320-bit values represented as five `uint64_t` limbs.
- The table is paired with `POW10_OFFSET_2[130]` and `MIN_BLOCK_2[130]`, declared above this chunk.
- The consumer treats one table row as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is `(256 + 64)`.

This chunk has no function definitions, type definitions, macros, or runtime statements. Its public behavior is entirely determined by positional correctness: every row must remain in the exact order expected by `POW10_OFFSET_2` indexing.

## Control Flow

There is no local control flow in this chunk. Control flow is imposed by consumers in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For negative decimal blocks in table mode, the consumer computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The same offset relationship is used to determine whether a negative block is the lowest non-zero block. Therefore, this chunk participates in the table-mode branch only after range guards have accepted the block index.

## State And Invariants

The chunk is immutable compile-time state. Important invariants visible from nearby declarations and consumers:

- `IDX_SIZE` is `128`, so offset groups correspond to exponent buckets of 128.
- `TABLE_SHIFT_CONST` is `120`, used by consumers when shifting the table value against the mantissa.
- `MID_INT_SIZE` is 320 bits, matching the five 64-bit limbs per row.
- `POW10_OFFSET_2` defines packed ranges in `POW10_SPLIT_2`; this chunk crosses several such ranges.

Approximate offset coverage for this chunk:

- Begins at `p = 12411`, inside `idx = 48` (`POW10_OFFSET_2[48] = 12119`, next offset `12615`).
- Fully contains offset groups `idx = 49..52`.
- Ends at `p = 14954`, inside `idx = 53` (`POW10_OFFSET_2[53] = 14700`, next offset `15245`).

This means both chunk boundaries split logical exponent groups. Rows before line 48372 and after line 50915 are required to reconstruct complete table segments for `idx = 48` and `idx = 53`.

## Dependencies

Internal dependencies:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` used by nearby constants.
- `POW10_OFFSET_2` maps exponent bucket plus block offset to the flattened `POW10_SPLIT_2` index.
- `MIN_BLOCK_2` defines the minimum non-zero block for each exponent bucket.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` define consumer interpretation.

External consumers:

- `float_to_string.h` uses `POW10_SPLIT_2[p]` in table mode for negative exponent block extraction.
- `float_to_string.h` uses `MIN_BLOCK_2` and `POW10_OFFSET_2` to skip guaranteed-zero blocks and detect when remaining lower blocks are zero.

## Risks

- Positional corruption is the main risk. Inserting, deleting, reordering, or changing any row shifts all later `p` indices and silently breaks decimal conversion.
- Boundary risk is high because this chunk starts and ends mid-table and mid-offset-group. Validation cannot be local to this chunk alone.
- Numeric literal edits are hard to review manually; a single digit error in any limb can produce rare conversion mismatches for only certain long-double exponents and block indices.
- The unsized array declaration `POW10_SPLIT_2[][5]` relies on initializer count matching the offset metadata. The compiler verifies row shape, but not semantic correspondence to `POW10_OFFSET_2`.
- The `u` suffix is used on very large literals. Type interpretation depends on fixed-width assignment into `uint64_t`; malformed literals could produce compile-time diagnostics or unintended type behavior.

## Unresolved Cross-Chunk References

- The declaration start and earlier entries of `POW10_SPLIT_2` are outside this chunk, so the table name and first index are inferred from surrounding context.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` are outside this line range but are required to map these rows to exponent/block semantics.
- The consumer logic in `float_to_string.h` is outside this source file; this chunk only exposes the constants it indexes.
- The generation method for these constants is not visible in the chunk. Any regeneration or correctness proof must come from generator scripts, upstream LLVM history, or tests outside this chunk.
- Complete logical groups for `idx = 48` and `idx = 53` span adjacent chunks.
