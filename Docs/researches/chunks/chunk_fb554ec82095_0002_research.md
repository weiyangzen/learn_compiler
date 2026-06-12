# Chunk Research: chunk_fb554ec82095_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0208_1990.c`
Line range: 4639-9911

## Scope

This chunk is a middle slice of the generated Newlib iconv CCS table for `jis_x0208_1990`. It contains no functions, structs, or executable statements. The visible content is static `__uint16_t` initializer data for UCS-to-JIS X 0208 conversion.

The requested range crosses a table boundary. Lines 4639-6792 are inside the speed-optimized `from_ucs_speed_jis_x0208_1990[]` table, starting near the end of Block 96 and continuing through Blocks 97-160 and Block 256. Lines 6793-6794 close that speed table and its `ICONV_FROM_UCS_CCS_JIS_X0208_1990 && !TABLE_USE_SIZE_OPTIMIZATION` conditional. Lines 6797-9911 start the size-optimized `from_ucs_size_jis_x0208_1990[]` table and include its header metadata, range list, range payload, and the beginning of the unranged-code pair list.

## APIs And Data Defined

- The chunk contributes to two private file-scope arrays, both conditionally compiled only for UCS-to-`jis_x0208_1990` conversion:
- `from_ucs_speed_jis_x0208_1990[]`: a speed-optimized 16-bit lookup table declared before this chunk. The portion visible here is direct block payload data. Each non-`INVALC` value is a two-byte JIS X 0208 code such as `0x5756`, `0x6049`, or `0x6E3F`; `INVALC` marks unmapped Unicode code points.
- `from_ucs_size_jis_x0208_1990[]`: a size-optimized 16-bit lookup table declared in this chunk. Its first three words are `0x01E9` ranges, `0x0E1F` unranged code pairs, and first unranged index `0x1572`.
- The size table range list begins at array index `0x0003`; each range entry has three words: first Unicode code point, last Unicode code point, and an array index to the range's contiguous mapping payload. Examples visible at the start are Greek, Cyrillic, punctuation, box drawing, kana, and CJK ranges.
- The visible size table later reaches the unranged pair section. Unranged entries are stored as sorted two-word pairs, `Unicode code point, JIS X 0208 code`. The requested range shows entries through about Unicode `0x6C55`, ending mid-list; later pairs are outside the chunk.
- The constants `INVALC` and `INVBLK` come from `ccs.h`. This chunk uses `INVALC` heavily in payload slots; the speed-table heading block that uses `INVBLK` is before this range.

## Control Flow

There is no local runtime control flow. Runtime behavior comes from the generic table converter in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`.

For the speed table, `find_code_speed()` indexes the heading block with `code >> 8` to find a 256-entry block offset, returns invalid if that heading entry is `INVBLK`, and otherwise reads `tblp[(code & 0x00FF) + idx]`. The speed-table entries in this chunk are therefore direct answers for UCS code points whose high byte maps to Blocks 96-160 or 256.

For the size table, `find_code_size()` first binary-searches the range triples declared at the beginning of `from_ucs_size_jis_x0208_1990[]`. If a code point falls inside a range, it reads from the range payload by subtracting the range's left boundary and adding the range payload index. If no range matches, it binary-searches the unranged pair list starting at index `0x1572`. The part of this chunk after the range payload supplies the first visible unranged pairs.

The selected path is controlled by `TABLE_USE_SIZE_OPTIMIZATION`, which `ccs.h` enables under `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`. The descriptor `_iconv_ccs_jis_x0208_1990` later points either at `from_ucs_size_jis_x0208_1990` with `TABLE_SIZE_OPTIMIZED` or at `from_ucs_speed_jis_x0208_1990` with `TABLE_SPEED_OPTIMIZED`.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its array words become read-only conversion data used by table-based iconv handlers.
- Non-`INVALC` values define which UCS code points can be encoded into JIS X 0208 and what 16-bit JIS row/cell code is emitted.
- `INVALC` slots are semantically significant. In `table_convert_from_ucs()`, a lookup result of `INVALC` causes `ICONV_CES_INVALID_CHARACTER`.
- For EUC-JP, `sources/newlib-cygwin/newlib/libc/iconv/ces/euc.c` uses `ICONV_CCS_JIS_X0208_1990` as the first non-ASCII character set. Its EUC converter sets the high bit on each returned JIS byte, so these table values indirectly determine emitted two-byte EUC-JP sequences for CS1 characters.

## Dependencies

- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccs.h` defines `__uint16_t` table conventions, `INVALC`, `INVBLK`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and size-table index constants such as `RANGES_NUM_INDEX`/`FIRST_RANGE_INDEX`.
- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.h` conditionally enables `ICONV_FROM_UCS_CCS_JIS_X0208_1990` when `_ICONV_TO_ENCODING_EUC_JP` is configured, and declares the external CCS descriptor.
- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.c` registers `_iconv_ccs_jis_x0208_1990` in the built-in CCS table list when either direction is compiled.
- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsnames.h` provides the `ICONV_CCS_JIS_X0208_1990` name used to locate this table by string.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` owns the generic lookup algorithms that interpret both speed and size table layouts.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/euc.c` uses this CCS as part of EUC-JP conversion and transforms returned JIS bytes into EUC bytes by setting their high bits.

## Risks And Invariants

- The file is generated and explicitly says not to edit it. Manual changes to a single numeric initializer can silently change character conversion behavior while still compiling.
- Speed-table block alignment is critical. Each visible speed block is expected to contain exactly 256 entries, and the heading block before this chunk must point to the correct block offsets. Adding or removing one initializer would shift every later mapping.
- Size-table header consistency is critical. `0x01E9` must match the number of range triples, `0x0E1F` must match the number of unranged pairs, and `0x1572` must point to the first unranged pair. Incorrect counts or offsets break `find_code_size()` binary search and may produce wrong mappings or invalid-character results.
- Size-table range triples must stay sorted and non-overlapping for the binary search logic. The unranged pair list must also stay sorted by Unicode code point.
- `0xFFFF` is reserved as `INVALC`; a legitimate mapping cannot use that value without being treated as invalid.
- The two optimization variants must remain semantically equivalent. A discrepancy between the speed-table portion and the size-table portion would make conversion results depend on compiler size/speed options.
- JIS X 0208 values are stored without EUC high bits. Changing them to EUC-encoded bytes would break the EUC layer, which already applies the high-bit transformation.

## Unresolved Cross-Chunk References

- The declaration and heading block for `from_ucs_speed_jis_x0208_1990[]` are before line 4639, so the exact high-byte-to-block index map for the speed entries visible here is outside this chunk.
- The beginning of Block 96 is before line 4639, so this chunk starts mid-block and is not independently countable as a complete speed-table segment.
- The size table continues after line 9911 with the rest of the unranged pair list through line 12120 and the closing conditional at line 12122.
- The `_iconv_ccs_jis_x0208_1990` descriptor that selects these arrays for runtime use is after this chunk, at the end of the file.
- The reverse-direction JIS-to-UCS tables are earlier in the file and are not visible here; round-trip equivalence cannot be verified from this chunk alone.
- The authoritative generator input for these numeric mappings is not present in this chunk. Regeneration rules, source standards data, and any intentional compatibility deviations must be checked elsewhere.
