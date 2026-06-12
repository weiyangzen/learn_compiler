# Chunk Research: chunk_70b08ba338a9_0002

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 4862-10373

## Scope and Structure

This chunk is entirely generated iconv table data for the CNS 11643 plane 14 coded character set. It begins in the middle of the `from_ucs_speed_cns11643_plane14[]` initializer and continues into the `from_ucs_size_cns11643_plane14[]` initializer. There is no executable function body in this range; behavior is provided by the common iconv CCS table consumers that interpret these arrays.

Within this range:

- Lines 4862-6756 continue and finish `from_ucs_speed_cns11643_plane14[]`, the UCS-to-CNS speed-optimized reverse mapping table.
- Lines 6758-6767 close the non-size-optimized `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` conditional and open the size-optimized reverse mapping conditional.
- Lines 6768-10373 start `from_ucs_size_cns11643_plane14[]` and include its header, all range descriptors, all range payload values, and a large prefix of the unranged key/value pairs.

## APIs and Data Exposed

This chunk contributes data to two internal static arrays:

- `from_ucs_speed_cns11643_plane14[]`: compiled when `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. Entries are `__uint16_t` values used to map UCS code points to CNS plane 14 two-byte codes. `INVBLK` and `INVALC` sentinel values come from the shared CCS infrastructure included outside this chunk.
- `from_ucs_size_cns11643_plane14[]`: compiled when both `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. Its header in this chunk is `0x00C5` ranges, `0x0D04` unranged codes, and first unranged code index `0x0658`.

The public descriptor `_iconv_ccs_cns11643_plane14` is outside this chunk, but it later selects one of these arrays as the UCS-to-CNS mapping table depending on the same macros.

## Control Flow

There is no local branching or call control flow. The meaningful control flow is preprocessor selection:

- The speed table segment is active only for from-UCS conversion without `TABLE_USE_SIZE_OPTIMIZATION`.
- The size table segment is active only for from-UCS conversion with `TABLE_USE_SIZE_OPTIMIZATION`.

Runtime lookup control is external. The speed form is structured as a heading-block/direct-index table. In the visible part, blocks 104-160 cover array indices `0x1A00` through `0x5200`; each block is a 256-entry page of UCS low-byte offsets containing either CNS code values or `INVALC`.

The size form is structured as metadata followed by range lookup data and then unranged pairs:

- Range descriptors at lines 6775-6971 list contiguous UCS ranges and payload offsets.
- Range payloads at lines 6973-7388 provide mapped CNS values for those ranges, with `INVALC` for holes inside a declared range.
- Unranged key/value pairs start at line 7389 and continue past this chunk boundary. Each visible pair uses the comment `Array index: 0x0658` and stores `UCS, CNS` values in ascending UCS order.

## State and Invariants

All state in this chunk is immutable table state: `static const __uint16_t` data. There are no mutable globals, no allocation, and no local side effects.

Important structural invariants visible here:

- Speed-table block comments advance monotonically from block 104/array index `0x1A00` through block 160/array index `0x5200`.
- Size-table metadata must remain consistent with the body: `0x00C5` means 197 range descriptors; `0x0D04` means 3332 unranged code values; `0x0658` is the first index used by the unranged section.
- Size-table range descriptor indices point into the following payload region, for example descriptors begin at index `0x0003` and payload ranges begin at `0x0252`.
- Unranged entries are stored as two-word pairs (`UCS`, `cns11643_plane14`). This chunk ends mid-list at `0x9656,0x3436`; continuation is required from the next chunk.

## Dependencies

This chunk depends on declarations and macros established outside the line range:

- `__uint16_t` from system/newlib headers.
- `INVBLK`, `INVALC`, table format constants, and lookup semantics from `ccsbi.h`/`ccs.h`.
- Compile-time selectors `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION`.
- The final `iconv_ccs_t` descriptor later in the file, which publishes whichever reverse table is compiled.

Data dependencies are bidirectional with the other mapping tables in the same file: the reverse mappings here should correspond to the plane14-to-UCS mappings in the earlier `to_ucs_*` tables.

## Risks

- Because this is generated positional data, inserting, deleting, or reordering any initializer value can corrupt many mappings without producing a compiler error.
- The chunk starts and ends inside table initializers. Reviewing it alone cannot prove array opening, closing, macro guards, or final descriptor wiring are correct.
- The size-optimized table relies on compact metadata counts and offsets. Any mismatch between `0x00C5`, `0x0D04`, `0x0658`, descriptors, payloads, and continuation data can break binary-search or offset-based lookup logic in shared CCS code.
- `INVALC` entries are intentional holes. Treating them as missing-data bugs without comparing against the source generator/specification would be risky.
- The file is marked generated; manual edits would likely be overwritten and may diverge from generated tables for related encodings.

## Unresolved Cross-Chunk References

- The declaration and heading block for `from_ucs_speed_cns11643_plane14[]` start before line 4862, so chunk 1 is needed to confirm the table header, early blocks, and macro guard opening.
- The `from_ucs_size_cns11643_plane14[]` unranged-pair list continues after line 10373 into chunk 3, and the closing brace/`#endif` for that table are not in this chunk.
- The final `_iconv_ccs_cns11643_plane14` descriptor that selects `from_ucs_speed_cns11643_plane14` or `from_ucs_size_cns11643_plane14` is in chunk 3.
- Cross-checking one-to-one consistency with `to_ucs_speed_cns11643_plane14[]` and `to_ucs_size_cns11643_plane14[]` requires data from chunk 1 and the earlier part of this file.
