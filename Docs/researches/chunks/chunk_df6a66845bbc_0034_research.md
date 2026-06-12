# Chunk Research: chunk_df6a66845bbc_0034

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 83751-86272

## Scope

This chunk is a contiguous data-only slice inside `constexpr uint64_t POW10_SPLIT_2[][5]`, the second large precomputed power-of-10 table in `ryu_long_double_constants.h`. The enclosing declaration begins earlier at line 35960, and this range does not include the table declaration header or terminator. Every visible line is one initializer row with five unsigned integer literals, matching one `uint64_t[5]` entry.

The requested line window contains 2,522 rows. Based on zero-based row position within `POW10_SPLIT_2`, the first visible row is approximately table entry `47790` and the last visible row is approximately entry `50311`. Cross-checking `POW10_OFFSET_2` shows that this spans portions of index groups `96` through `99`: group `96` covers table entries `47148..48120`, group `97` covers `48121..49103`, group `98` covers `49104..50096`, and group `99` covers `50097..51099`.

## APIs And Data Surface

The chunk exports no functions, classes, templates, macros, or named symbols on its own. Its public surface is as part of the header-level `constexpr uint64_t POW10_SPLIT_2[][5]` array.

Each row is a fixed-width representation of a precomputed integer used by Ryu long-double decimal conversion. The five limbs are consumed as a `UInt<MID_INT_SIZE>`-compatible value, where this header defines `MID_INT_SIZE` as `256 + 64`, matching five 64-bit words. The literals use the `u` suffix and are assigned to `uint64_t`; values larger than 32 bits are still accepted because the target element type is `uint64_t`.

There are no local guards, casts, helper aliases, or comments in this chunk. Correct interpretation depends on constants declared outside the chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

## Control Flow

There is no executable control flow in the chunk. Runtime control flow is external and index-driven:

1. `float_to_string.h` computes a negative decimal exponent bucket with `idx = -exponent / IDX_SIZE`.
2. It rejects blocks below `MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It rejects `p >= POW10_OFFSET_2[idx + 1]`.
5. It loads `POW10_SPLIT_2[p]` into a multiprecision value and uses it in `mul_shift_mod_1e9`.

For this chunk, rows are reachable when that external `p` falls between roughly `47790` and `50311`. The chunk itself provides no bounds checking; it relies entirely on the offset/min-block metadata and caller-side checks.

## State And Invariants

The state is immutable compile-time data. There are no writes, mutation, synchronization, allocation, or initialization order dependencies beyond normal header inclusion.

Important invariants visible in the chunk:

- Every row has exactly five elements.
- Rows preserve the same limb order as the rest of `POW10_SPLIT_2`.
- The chunk begins and ends in the middle of the table, so both neighboring chunks must preserve comma-separated initializer continuity.
- A short run around lines 85044-85073 contains leading zero limbs and then small low-limb-only values before returning to dense five-limb rows. This is likely a normal sparse/low-magnitude segment for a specific exponent/block transition, not a structural separator.

## Dependencies

Direct header dependencies are inherited from the full file:

- `hdr/stdint_proxy.h` for fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.

Functional dependencies are outside this file. `sources/llvm-project/libc/src/__support/float_to_string.h` includes or otherwise uses the constants from either the ordinary Ryu constants header or this long-double variant, and table mode accesses `POW10_SPLIT_2[p]` for negative exponent conversion. The array shape must stay compatible with that consumer's `UInt<MID_INT_SIZE>` construction and arithmetic routines.

## Risks

The main risk is silent numeric corruption. A single changed literal, dropped row, duplicated row, or row-order shift would still compile but could produce incorrect long-double-to-decimal output for the affected exponent/block range.

The second risk is metadata/table drift. Because callers address this table through `POW10_OFFSET_2` and `MIN_BLOCK_2`, any row-count change in this chunk must be reflected in those offset tables and in all later chunks. This chunk spans multiple offset groups, so an insertion or deletion here would desynchronize later groups.

The third risk is partial-edit syntax damage. Since the chunk starts and ends inside a large initializer, changing boundary commas or braces can break compilation in adjacent chunks even if the visible rows remain valid.

There is also a portability/readability risk around literal suffixes: the `u` suffix does not itself force 64-bit width, but C++ selects a type that can hold each decimal literal. Keeping the destination element type as `uint64_t` is therefore part of the intended interpretation.

## Unresolved Cross-Chunk References

The declaration of `POW10_SPLIT_2`, the beginning of the initializer, and the earlier rows are outside this chunk. The final table size, closing braces, and following declarations are also outside this chunk.

The exact generation algorithm for these constants is not visible here. Validation requires cross-checking against the generator or upstream LLVM libc source, not just local syntax inspection.

The mapping from table row `p` to long-double exponent/block behavior depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the caller logic in `float_to_string.h`; only enough surrounding context was inspected to identify this dependency. Whole-file research should merge this chunk with adjacent `POW10_SPLIT_2` chunks to confirm total row count and offset coverage.
