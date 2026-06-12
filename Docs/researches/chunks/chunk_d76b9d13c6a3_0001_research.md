# Chunk Research: chunk_d76b9d13c6a3_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0208_1990.c`
Line range: 1-4638

## Scope

This chunk is the opening part of a generated Newlib iconv CCS table source for `jis_x0208_1990`. It contains the file prologue, conditional compilation gates, all forward JIS X 0208-1990 to UCS table data in both speed-optimized and size-optimized layouts, and the beginning of the reverse UCS to JIS X 0208-1990 speed-optimized table.

The chunk is data-only C source. It declares `static const __uint16_t` arrays behind feature macros and contains no executable functions. The full CCS descriptor `_iconv_ccs_jis_x0208_1990` is outside this chunk near the end of the file, so the arrays visible here become externally reachable only through later descriptor initialization and the generic table/EUC conversion handlers.

## APIs And Data Defined

- Lines 1-15 identify the generated table file, include `ccsbi.h`, and include `_ansi.h`, `sys/types.h`, `sys/param.h`, `ccs.h`, and `ccsnames.h` when either `ICONV_TO_UCS_CCS_JIS_X0208_1990` or `ICONV_FROM_UCS_CCS_JIS_X0208_1990` is enabled.
- Lines 21-2603 define `to_ucs_speed_jis_x0208_1990[]` when `ICONV_TO_UCS_CCS_JIS_X0208_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. The comment states a 39,936-byte 16-bit JIS-to-UCS speed table.
- The speed table begins with a 256-entry heading block. Each high-byte entry either points to a 256-entry block offset such as `0x0100`, `0x0200`, and so on, or uses `INVBLK` for an absent high-byte block. Data blocks use UCS code points for valid JIS cells and `INVALC` for invalid cells.
- Visible forward mappings include JIS punctuation/symbol rows to Unicode punctuation and fullwidth forms, fullwidth digits and Latin letters, hiragana, katakana, Greek, Cyrillic, box drawing, and large CJK ideograph ranges. Example early values include `0x2121 -> 0x3000`, `0x2140 -> 0x005C`, and row data for hiragana and katakana blocks.
- Lines 2609-3677 define `to_ucs_size_jis_x0208_1990[]` when `ICONV_TO_UCS_CCS_JIS_X0208_1990` and `TABLE_USE_SIZE_OPTIMIZATION` are both defined. The comment states a 14,276-byte 16-bit JIS-to-UCS size table.
- The size table uses the generic range format from `ccs.h`: index 0 is the range count, index 1 is the unranged count, index 2 is the first unranged-pair index, and index 3 starts the `(first code, last code, array index)` range list. This table declares `0x0055` ranges, `0x0001` unranged code, and first unranged index `0x1BE0`.
- The size table covers the same forward mapping as the speed table, but stores dense valid ranges plus an unranged pair. The visible unranged pair at line 3674 is `0x227E -> 0x25EF`; the generated comment says "Unranged codes (85 codes)" even though the table header count is `0x0001`.
- Lines 3684-4638 begin `from_ucs_speed_jis_x0208_1990[]` when `ICONV_FROM_UCS_CCS_JIS_X0208_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. The comment states a 48,128-byte 16-bit UCS-to-JIS speed table.
- The reverse speed table also starts with a 256-entry heading block and then maps valid UCS low-byte positions back to packed JIS codes such as `0x2121`, `0x2140`, or later row/column values. The requested chunk ends in the middle of this array, inside the reverse table's `Block 96` data.

## Control Flow

There is no direct runtime control flow in this chunk. The only local branching is preprocessor selection:

- The whole file body is compiled only if at least one JIS X 0208-1990 direction macro is enabled.
- Forward JIS-to-UCS tables are compiled only under `ICONV_TO_UCS_CCS_JIS_X0208_1990`.
- Reverse UCS-to-JIS tables are compiled only under `ICONV_FROM_UCS_CCS_JIS_X0208_1990`.
- `TABLE_USE_SIZE_OPTIMIZATION`, set by `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` in `ccs.h`, chooses between speed and size table layouts for each direction.

At runtime, external code interprets these arrays through `ces/table.c`: speed tables call `find_code_speed(code, tblp)`, which indexes the heading by `code >> 8`, rejects `INVBLK`, then returns `tblp[(code & 0x00FF) + idx]`; size tables call `find_code_size(code, tblp)`, which binary-searches the range list and then the unranged pairs. For EUC-JP, `ces/euc.c` strips or applies the high bit around the two-byte CS1 sequence and delegates the 7-bit JIS code to the generic table CES handlers.

## State And Data Effects

- The arrays are immutable static storage. This chunk performs no allocation, I/O, mutation, or conversion by itself.
- The values define conversion state indirectly: they determine which byte pairs are valid JIS X 0208-1990 characters, which Unicode scalar values they map to, and which Unicode values can be encoded back to JIS X 0208-1990.
- `INVALC` and `INVBLK` are both `0xFFFF` from `ccs.h`; table consumers use them as invalid character/block sentinels, not as Unicode or JIS data.
- The table elements are 16-bit. This is sufficient for the visible mappings because JIS output codes and UCS-2-era Unicode code points in this file fit within `__uint16_t`.
- For EUC-JP, `euc.c` treats `jis_x0208_1990` as the primary 2-byte CS1 set with no prefix and `touchmsb = 1`, so conversion to/from EUC-JP depends on these arrays after adding or removing the high bit from each byte.

## Dependencies

- `ccsbi.h` enables `ICONV_TO_UCS_CCS_JIS_X0208_1990` for `_ICONV_FROM_ENCODING_EUC_JP` and `ICONV_FROM_UCS_CCS_JIS_X0208_1990` for `_ICONV_TO_ENCODING_EUC_JP`, unless Newlib is configured for external CCS tables.
- `ccs.h` defines `iconv_ccs_t`, table layout constants, `TABLE_USE_SIZE_OPTIMIZATION`, `TABLE_16BIT`, `TABLE_SPEED_OPTIMIZED`, `TABLE_SIZE_OPTIMIZED`, `INVALC`, and `INVBLK`.
- `ccsnames.h` defines `ICONV_CCS_JIS_X0208_1990` as the CCS name string `jis_x0208_1990`.
- `ccsbi.c` registers `_iconv_ccs_jis_x0208_1990` in the built-in CCS table list when either direction macro is enabled.
- `ces/table.c` provides the generic table lookup algorithms that know how to interpret both the speed and size layouts used here.
- `ces/euc.c` names `jis_x0208_1990` as EUC-JP's first character set and calls the generic table CES handlers for actual JIS X 0208 conversions.
- `newlib/libc/iconv/ccs/Makefile.inc` includes this generated source in the CCS build list, and `newlib/libc/iconv/lib/encoding.deps` lists it as one of the CCS dependencies for EUC-JP.

## Risks And Invariants

- The file is explicitly generated and marked "don't edit it"; manual edits risk breaking parity between the speed table, size table, reverse tables, external binary `.cct` data, and whatever generator/source mapping produced them.
- Speed-table heading offsets must point to the correct 256-entry block boundaries. A single wrong offset or missing `INVBLK` can make `find_code_speed` read a valid table location for the wrong high-byte block.
- `INVALC` and valid data both use 16-bit cells. Any accidental valid mapping to `0xFFFF` would be indistinguishable from an invalid marker to the shared lookup code.
- The speed and size forward tables are alternate representations of the same JIS-to-UCS mapping. They must stay semantically identical or conversions will depend on compiler optimization flags.
- Forward and reverse tables are not simple inverses when Unicode duplicates or compatibility mappings exist. The reverse table must preserve the generated policy for duplicate Unicode code points rather than being mechanically rebuilt from the forward table without conflict handling.
- The JIS code values are 7-bit row/cell values such as `0x2121`, while EUC-JP byte streams carry the same values with the high bit set. Mixing those layers would cause all primary EUC-JP two-byte characters to be rejected or mis-mapped.
- The chunk ends inside `from_ucs_speed_jis_x0208_1990[]`; any syntax, table-length, or descriptor-level validation requires later chunks.
- The visible generated comment "Unranged codes (85 codes)" conflicts with the size-table header value `0x0001`; this may be a generator comment bug, but consumers rely on the numeric header, not the comment.

## Unresolved Cross-Chunk References

- The remainder of `from_ucs_speed_jis_x0208_1990[]` after line 4638 is outside this chunk, including the rest of `Block 96`, subsequent reverse speed blocks, and the array terminator.
- The reverse UCS-to-JIS size-optimized table starts later in the same file and is not visible here.
- The public `_iconv_ccs_jis_x0208_1990` descriptor that selects the appropriate visible array pointers is outside this chunk near the end of the source file.
- The closing `#endif` for the file-level JIS X 0208-1990 feature gate is outside this chunk.
- The original mapping source or generator inputs for `jis_x0208_1990.c` are not visible here; only generated results and comments are present.
