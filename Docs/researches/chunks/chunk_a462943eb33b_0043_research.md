# Chunk Research: chunk_a462943eb33b_0043

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 106389-108900

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer that begins earlier at line 35960. The visible range contains 2,512 complete table rows, each with five unsigned integer limbs. No declarations, functions, preprocessor branches, namespaces, or closing delimiters occur inside this chunk.

## APIs and Data Exposed

The chunk contributes entries to the header-level `POW10_SPLIT_2` table. Because the table is declared as `constexpr` in a header, these rows become compile-time data available to every translation unit that includes the long-double Ryu constants header, directly or through `float_to_string.h`.

Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The limbs are `uint64_t` values, but the fifth limb in this chunk is often much smaller than 64 bits. The table width of five limbs matches `MID_INT_SIZE = 256 + 64`, meaning consumers can materialize each row into a 320-bit `UInt<MID_INT_SIZE>` value. The chunk does not name individual entries; index meaning is derived from the preceding `POW10_OFFSET_2` and `MIN_BLOCK_2` tables and from the position of these rows inside the full `POW10_SPLIT_2` array.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is external: consumers compute an index `p` and load `POW10_SPLIT_2[p]`.

In the visible consumer path in `sources/llvm-project/libc/src/__support/float_to_string.h`, negative-exponent table mode computes:

```cpp
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The loaded row is then passed into `internal::mul_shift_mod_1e9(...)` to extract a base-1e9 decimal block for long-double formatting. Adjacent logic also uses `MIN_BLOCK_2` and `POW10_OFFSET_2[idx + 1]` to skip known-zero blocks and detect the lowest nonzero block. This chunk is therefore passive lookup data, but incorrect row order or row values would directly change decimal conversion output.

## State and Invariants

The chunk stores immutable compile-time state only. Important invariants visible or inferable from the chunk and surrounding declaration:

- Every initializer row must contain exactly five elements so it can initialize the five-limb table element type.
- Row order is semantically significant; no per-row keys exist.
- Values are unsigned integer literals with a `u` suffix and must remain within `uint64_t` range.
- The chunk starts and ends on complete rows, but neither boundary aligns to a table declaration or semantic exponent group visible in this chunk.
- All indexing safety depends on consistency across the full `POW10_SPLIT_2` row count and the offset metadata in `POW10_OFFSET_2` and `MIN_BLOCK_2`.

## Dependencies

Local declarations needed by this chunk's table:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t` for related constants in the same header.
- `MID_INT_SIZE`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` define the table's representation and indexing contract outside this chunk.

Known consumer dependency:

- `sources/llvm-project/libc/src/__support/float_to_string.h` reads `POW10_SPLIT_2` in table mode for negative decimal block extraction, especially in `get_negative_block`, `is_lowest_block`, and `zero_blocks_after_point` support logic.

## Risks

- Generated-data fragility: this is a large generated constants table with no local assertions in the chunk. Single-value corruption can compile cleanly while causing rare long-double formatting mismatches.
- Index coupling: this slice has no local markers tying rows to exponents or blocks. Any insertion, deletion, or reordering would desynchronize offsets from table contents.
- Review difficulty: most rows have high-entropy numeric limbs, making manual validation impractical without regenerating constants or running exhaustive/targeted conversion tests.
- Header footprint: because this is `constexpr` data in a header, changes can affect compile time, object code generation, and every include-site that instantiates or references the table.
- Boundary opacity: chunk boundaries do not expose the preceding or following semantic group, so this report cannot confirm whether the first or last row corresponds to a specific `idx`/block range.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT_2` declaration starts at line 35960 and continues far beyond this chunk; full table length and closing syntax are outside the requested range.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, declared near the top of the file, are required to map logical exponent/block requests to these row positions.
- The preceding chunk contains the rows immediately before line 106389 and is needed to verify continuity at the starting boundary.
- The following chunk contains rows after line 108900 and is needed to verify continuity at the ending boundary.
- Any generator script or upstream source of truth for these constants is not visible in this chunk; validating numeric correctness requires cross-file or external generation context.
