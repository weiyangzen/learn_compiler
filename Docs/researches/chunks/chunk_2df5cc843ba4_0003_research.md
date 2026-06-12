# Chunk Research: chunk_2df5cc843ba4_0003

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/ksx1001.c`
Line range: 9237-15321

## Scope

This chunk is a middle slice of the `from_ucs_size_ksx1001[]` static `__uint16_t` table, compiled only when `ICONV_FROM_UCS_CCS_KSX1001` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. The table maps 16-bit UCS code points to KS X 1001 two-byte codes in the generic newlib iconv table format. The full table starts at line 9102 with header words and ends at line 15571; this chunk starts inside the range-descriptor list and ends before the table terminator.

## APIs And Data Contract

- Public surface is indirect: this chunk contributes data to `_iconv_ccs_ksx1001`, whose descriptor points `from_ucs` at `from_ucs_size_ksx1001` when size optimization is enabled.
- The table format is defined by `ccs.h`: element 0 is range count, element 1 is unranged-code count, element 2 is the first unranged pair index, and element 3 begins the range triples.
- The relevant header values, outside this chunk, are `0x01B6` ranges, `0x1338` unranged entries, and first unranged index `0x1424`.
- Range triples are `(first UCS, last UCS, payload array index)`. Payload entries are KS X 1001 output values or `INVALC` (`0xFFFF`) holes.
- Unranged entries are sorted `(UCS, KS X 1001)` pairs beginning at array index `0x1424`; the comments repeatedly show `Array index: 0x1424` but these are pair entries, not all the same physical array index.

## Chunk Layout

- Lines 9237-9546: continuation of the range-descriptor list. The chunk starts at descriptor `0x63A5-0x63AA -> 0x0ACC` and continues through the final descriptors for compatibility/fullwidth ranges, ending with `0xFFE0-0xFFE6 -> 0x141D`.
- Lines 9547-10649: range payload section. Each block corresponds to a descriptor and supplies direct indexed results for every UCS value in that range. Holes inside otherwise dense ranges are marked `INVALC`.
- Lines 10650-15321: first large portion of the unranged pair section. It begins at low punctuation and symbols such as `0x00A1 -> 0x222E`, then covers many CJK/Hangul mappings through `0xD248 -> 0x457D` at the chunk end.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is driven by `find_code_size()` in `iconv/ces/table.c`:

- `table_convert_from_ucs()` rejects input above `0xFFFF` or equal to `INVALC`, then calls `find_code_size()` for 16-bit size-optimized tables.
- `find_code_size()` first binary-searches the range descriptors. If a UCS value is within a listed range, it calculates `payload_index + code - range_left` and returns that payload value.
- If no range matches, it binary-searches the unranged pair list using `FIRST_UNRANGED_INDEX_INDEX` and `UNRANGED_NUM_INDEX`.
- A returned `INVALC` becomes `ICONV_CES_INVALID_CHARACTER`; otherwise the two-byte KS X 1001 value is written high byte first.

## State And Invariants

- The table is immutable static data; there is no local mutable state.
- Descriptor ranges must remain sorted and non-overlapping for the binary search to be correct.
- Payload indexes in descriptors must point to the matching range payload positions. For example, the chunk includes descriptor `0xF900-0xFA0B -> 0x12B3`, and the payload section later contains the compatibility ideograph block at that array index.
- Payload block lengths must exactly equal `last - first + 1`, including `INVALC` placeholders.
- Unranged pairs must remain sorted by UCS value. This is visible from the sequence beginning at `0x00A1`, then symbols, CJK ideographs, and Hangul syllables.
- KS X 1001 values are encoded as packed two-byte row/cell values such as `0x2146`, `0x4B50`, and `0x457D`; this chunk does not validate row/cell bounds independently.

## Dependencies

- Compile-time gates: `ICONV_FROM_UCS_CCS_KSX1001`, `TABLE_USE_SIZE_OPTIMIZATION`, and the size preference aliases in `ccs.h`.
- Type and sentinel definitions: `__uint16_t`, `INVALC`, `TABLE_16BIT`, and `TABLE_SIZE_OPTIMIZED`.
- Generic lookup code: `table_convert_from_ucs()` and `find_code_size()` in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`.
- Registration path: `_iconv_ccs_ksx1001` in the same source file and `_iconv_ccs[]` in `ccsbi.c`.
- CES users: EUC-KR configuration references `ICONV_CCS_KSX1001` for two-byte conversion.

## Risks

- Any off-by-one in descriptor start/end values or payload indexes silently maps a wide run of characters to wrong KS X 1001 bytes.
- Removing or inserting a payload value requires updating all later payload indexes and the first unranged index; the flat array has no structural guard.
- Reordering unranged pairs breaks binary search lookup without a compiler error.
- `INVALC` is both the invalid sentinel and a possible 16-bit value; the converter treats it as invalid output, so it must never be used as a legitimate mapping.
- The chunk boundary is not semantic. It starts mid descriptor table and ends mid unranged list, so this report cannot independently prove the table's declared counts or final sortedness.

## Unresolved Cross-Chunk References

- Lines 9102-9236 define the table declaration, header constants, and earlier range descriptors required to interpret this chunk's array indexes.
- Lines 15322-15571 continue the unranged pair list through `0xD79D -> 0x487E` and close the array.
- Lines 15575-15609 define `_iconv_ccs_ksx1001`, the descriptor that exposes this table to iconv.
- Earlier chunks define `to_ucs_*` tables and `from_ucs_speed_ksx1001[]`; they are alternative lookup data for other directions or optimization modes and must remain consistent with this size-optimized mapping.
