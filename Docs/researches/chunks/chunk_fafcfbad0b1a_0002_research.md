# Chunk Research: chunk_fafcfbad0b1a_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c`
Line range: 4634-9834

## Scope

This chunk is a generated iconv CCS table fragment for CNS 11643 plane 2. It contains no functions and no executable statements; its behavior is entirely data-driven through static `__uint16_t` arrays selected by compile-time feature macros and later wired into the file-level `_iconv_ccs_cns11643_plane2` descriptor outside this chunk.

The chunk begins in the middle of `from_ucs_speed_cns11643_plane2[]`, the speed-optimized UCS-to-CNS11643-plane2 table declared before this range. It then closes that table and starts `from_ucs_size_cns11643_plane2[]`, the size-optimized UCS-to-CNS11643-plane2 table. The requested range ends inside the unranged-code portion of the size-optimized table, so the size table is incomplete from this chunk alone.

## APIs And Exports

Visible declarations and data surfaces:

- `from_ucs_speed_cns11643_plane2[]`: a `static const __uint16_t` table active under `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`. This chunk includes its continuation from line 4634 and its closing brace at line 6681, followed by the closing preprocessor guard at line 6683.
- `from_ucs_size_cns11643_plane2[]`: a `static const __uint16_t` table active under `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && TABLE_USE_SIZE_OPTIMIZATION`. This chunk includes the declaration at lines 6690-6695, the table header, all range descriptors visible through this chunk, the range payload section, and the start of the unranged `(UCS, CNS)` pairs through line 9834.

There are no public symbols defined in this line range. Both arrays are `static`; file-level export happens later through `_iconv_ccs_cns11643_plane2`, which selects either `from_ucs_speed_cns11643_plane2` or `from_ucs_size_cns11643_plane2` based on `TABLE_USE_SIZE_OPTIMIZATION`.

## Data Layout

### Speed-Optimized UCS-To-CNS Table

Lines 4634-6681 continue the direct-block speed table that starts before this chunk. The table uses a heading block followed by fixed-size blocks addressed by high-byte/index offsets. Within this range the visible block comments run from:

- tail of block 98 immediately before/at line 4634,
- block 99 at array index `0x1500`,
- continuing through block 160 at array index `0x5200`.

Entries are 16-bit CNS code values such as `0x6876`, `0x6F28`, `0x722A`, or the invalid sentinel `INVALC`. The speed table is intended for direct indexed lookup: the converter can use the heading block and per-block offsets to find a UCS code's table slot and read a CNS11643-plane2 code, or reject the input when the slot is `INVALC`.

The speed table closes at line 6681. This chunk therefore owns the final portion of the speed table but depends on the previous chunk for its declaration, heading block, and earlier data blocks.

### Size-Optimized UCS-To-CNS Table

Lines 6690-9834 start and partially populate the size-optimized table. The header at lines 6696-6698 gives the table contract:

- `0x027E`: number of ranges.
- `0x0B48`: number of unranged code values.
- `0x1FAC`: first unranged-code array index.

The size table then contains:

- Range descriptors at lines 6699-7337, where each descriptor is `(first UCS code, last UCS code, payload array index)`.
- Ranges content beginning at line 7338, where each payload block contains CNS values for the corresponding inclusive UCS range, with `INVALC` for holes inside otherwise compact ranges.
- Unranged code pairs beginning at line 9018. Each visible unranged entry is `(UCS code, CNS code)`, for example `0x4E07 -> 0x2126`, and the chunk ends at `0x61BF -> 0x572C` on line 9834.

The size-optimized table is ordered by UCS code in both the range descriptor list and the visible unranged-pair section. It appears designed for lookup code that first checks compact ranges and then searches the unranged pair list.

## Control Flow

There is no local runtime control flow in this chunk. The effective control flow is preprocessor and table-reader driven:

- If `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` is not defined, neither UCS-to-CNS table in this chunk is compiled.
- If `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` is defined without `TABLE_USE_SIZE_OPTIMIZATION`, the speed table fragment in lines 4634-6683 participates in the compiled object.
- If both `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION` are defined, the size table starting at line 6690 participates instead.
- Runtime conversion logic is outside this file/chunk and consumes the selected table through the file-level CCS descriptor.

Within table consumers, invalid input or unmapped Unicode values are represented by `INVALC`, while invalid high-level blocks in the speed table heading are represented by `INVBLK` in the earlier chunk.

## State

The chunk defines immutable static data only:

- No mutable globals.
- No heap allocation.
- No thread-local or process state.
- No side effects.

The only state-like information is structural metadata encoded in table constants, especially the size-table counts and indices at lines 6696-6698. Consumers must interpret these values consistently with the shared CCS lookup implementation.

## Dependencies

Visible dependencies are inherited from the file context:

- `__uint16_t` from included system/newlib headers.
- `INVALC` and `INVBLK` sentinels from the iconv CCS support headers, with `INVALC` heavily used in this chunk.
- Feature macros `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` and `TABLE_USE_SIZE_OPTIMIZATION`.
- The file-level `iconv_ccs_t` descriptor outside this chunk, which points to the selected UCS-to-CNS table.
- External lookup routines in the newlib iconv CCS machinery that understand the speed and size table formats.

The generated comments and numeric values imply the table generator also owns invariants such as range counts, payload indices, and sorted order, but that generator is not visible in this chunk.

## Risks And Edge Cases

- Chunk boundary risk: line 4634 starts inside the speed table. A standalone review of this chunk cannot validate the opening declaration, heading block, or earlier blocks needed for correct direct indexing.
- Truncation risk: line 9834 ends inside the size table's unranged-pair section. This chunk cannot validate the complete count of `0x0B48` unranged values or the closing brace/preprocessor guard.
- Index/count consistency is critical. The size table header advertises `0x027E` ranges, `0x0B48` unranged codes, and first unranged index `0x1FAC`; any changed entry count, inserted value, or removed `INVALC` would shift array indices and silently corrupt conversions.
- Sorted-order assumptions are likely. The range descriptors and unranged pairs are in ascending UCS order in the visible region; binary-search consumers would fail if generation or manual edits broke this property.
- Sentinel correctness matters. `INVALC` entries distinguish unmapped holes from real CNS codes, including within compact ranges. Replacing them with `0x0000` or deleting them would change offsets and lookup results.
- The source states it is generated and should not be manually edited. Manual maintenance has high risk because the arrays encode dense positional contracts rather than self-describing records throughout.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_fe966bf7be2c_0001` is needed for file headers, macro includes, `to_ucs_*` tables, the start of `from_ucs_speed_cns11643_plane2[]`, and its heading block.
- Next chunk `chunk_4fcbe99c976f_0003` is needed for the rest of `from_ucs_size_cns11643_plane2[]`, the close of its preprocessor guard, and the `_iconv_ccs_cns11643_plane2` descriptor that exposes the selected table to iconv.
- The actual lookup algorithms and `iconv_ccs_t` structure are outside this source file, likely in shared newlib iconv CCS support files included via `ccs.h` and `ccsbi.h`.
- The generator that produced the table and could verify counts/order is not visible here.
