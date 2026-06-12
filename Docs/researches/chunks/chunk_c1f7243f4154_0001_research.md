# Chunk Research: chunk_c1f7243f4154_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0212_1990.c`  
Line range: 1-4634

## Scope

This chunk is the first part of an automatically generated Newlib iconv coded character set (CCS) table for `jis_x0212_1990`. It includes the file prologue, compile-time enablement guards, both complete JIS X 0212 to UCS lookup-table variants, and the beginning of the UCS to JIS X 0212 speed-optimized table.

The source states that it is generated and should not be edited manually. Most content is declarative table data rather than executable logic.

## APIs and Data Exposed in This Chunk

- Includes `ccsbi.h` first. That generated dependency decides whether this built-in CCS table should be compiled for the active iconv configuration.
- When either `ICONV_TO_UCS_CCS_JIS_X0212_1990` or `ICONV_FROM_UCS_CCS_JIS_X0212_1990` is defined, the file also includes `_ansi.h`, `sys/types.h`, `sys/param.h`, `ccs.h`, and `ccsnames.h`.
- Defines `static const __uint16_t to_ucs_speed_jis_x0212_1990[]` when `ICONV_TO_UCS_CCS_JIS_X0212_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is not defined.
- Defines `static const __uint16_t to_ucs_size_jis_x0212_1990[]` when `ICONV_TO_UCS_CCS_JIS_X0212_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is defined.
- Starts defining `static const __uint16_t from_ucs_speed_jis_x0212_1990[]` when `ICONV_FROM_UCS_CCS_JIS_X0212_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. This definition continues past line 4634 and is incomplete in this chunk.

All arrays are file-local via `static`, immutable via `const`, and typed as `__uint16_t`. The exported `iconv_ccs_t _iconv_ccs_jis_x0212_1990` descriptor is not in this chunk, but later code in the same file selects these arrays by preprocessor mode.

## Control Flow and Table Format

There is no runtime branching or function body in this chunk. Control flow is entirely compile-time:

- The outer guard suppresses all table data unless at least one conversion direction is requested.
- The `ICONV_TO_UCS_CCS_JIS_X0212_1990` branch emits one of two forward mapping tables:
  - Speed mode: a two-level block table. The heading block maps high-byte/block selectors to array offsets or `INVBLK`, and each 256-entry block maps low-byte positions to UCS code points or `INVALC`.
  - Size mode: a compact table containing metadata, sorted ranges, range payload values, and explicit unranged code/value pairs.
- The `ICONV_FROM_UCS_CCS_JIS_X0212_1990` branch begins the reverse speed table. It follows the same heading-block plus block-payload pattern, but values are JIS X 0212 codes such as `0x2921`, `0x4842`, and `0x4930`.

The consumer logic is outside this chunk, in Newlib iconv CCS lookup code and the later file-level descriptor. Based on `ccs.h`, size-optimized arrays begin with `RANGES_NUM_INDEX`, `UNRANGED_NUM_INDEX`, `FIRST_UNRANGED_INDEX_INDEX`, and range triples beginning at `FIRST_RANGE_INDEX`; speed tables use `INVBLK` and `INVALC` sentinel markers.

## State and Data Content

The chunk contributes only static read-only state:

- `to_ucs_speed_jis_x0212_1990` is documented as 35,328 bytes and runs from the heading block through block 110. The heading block marks invalid high-byte slots with `INVBLK` and points valid JIS rows to payload offsets from `0x0100` through `0x4400`.
- Forward speed table entries cover non-CJK symbols and alphabets early on, then large CJK ideograph ranges. Examples visible in this chunk include diacritics and Greek at JIS blocks 35 and 39, Cyrillic at block 40, Latin extended letters at blocks 42-44, and ideograph ranges from block 49 through block 110 ending around UCS `0x9FA5`.
- `to_ucs_size_jis_x0212_1990` is documented as 12,602 bytes. Its header values are `0x0049` ranges, `0x0004` unranged codes, and first unranged index `0x1895`. The range list maps JIS code intervals such as `0x222F-0x2239`, `0x2A21-0x2A77`, and later CJK row ranges into contiguous value arrays. The chunk includes the complete size-optimized forward table and four explicit unranged pairs beginning with `0x2921 -> 0x00C6`.
- `from_ucs_speed_jis_x0212_1990` is documented as 45,568 bytes. This chunk includes its heading block and payload blocks 1 through part of block 113. The heading maps UCS high-byte regions to block offsets and skips unmapped regions with `INVBLK`.

Invalid or unmapped table cells consistently use `INVALC`; invalid whole speed-table blocks use `INVBLK`. Both macros come from `ccs.h` and expand to `0xFFFF`.

## Dependencies

- `ccsbi.h` supplies generated build-time enablement macros. For JIS X 0212, it ties the table to EUC-JP configuration macros by defining `ICONV_TO_UCS_CCS_JIS_X0212_1990` for `_ICONV_FROM_ENCODING_EUC_JP` and `ICONV_FROM_UCS_CCS_JIS_X0212_1990` for `_ICONV_TO_ENCODING_EUC_JP`.
- `ccs.h` supplies `iconv_ccs_t`, table type constants, size-table metadata indexes, and sentinel constants `INVALC`, `INVBLK`, and `LOST_C`.
- `ccsnames.h` is needed later for the CCS name constant used by the descriptor, though that descriptor is outside this chunk.
- `_ansi.h`, `sys/types.h`, and `sys/param.h` supply Newlib integer typedefs and endian/platform definitions used by the broader CCS table infrastructure.

## Risks and Maintenance Notes

- Manual edits are risky because table consumers depend on exact positional layout. In speed tables, a wrong heading offset shifts an entire 256-entry block. In size tables, a wrong range count, first-unranged index, or range-array index corrupts binary-search/offset lookup behavior.
- The file uses `__uint16_t`; all UCS values represented here must fit in the Basic Multilingual Plane. That matches visible JIS X 0212 mappings in this chunk, but it is an implicit format limitation.
- `INVBLK` and `INVALC` both expand to `0xFFFF`, so context determines whether the sentinel means an absent block or an absent code. Consumers must use the correct interpretation for heading blocks versus payload cells.
- Size optimization is selected by `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` through `TABLE_USE_SIZE_OPTIMIZATION`. Build flags can therefore change which table data is linked without changing this source file.
- This generated table duplicates the same mapping in speed and size layouts. A regeneration bug or hand edit could make the two variants disagree, so validation should compare forward speed and size results for representative valid and invalid codes.
- Because the chunk ends inside `from_ucs_speed_jis_x0212_1990`, reverse speed-table completeness, termination, and its closing preprocessor guard cannot be validated from this chunk alone.

## Unresolved Cross-Chunk References

- The remainder of `from_ucs_speed_jis_x0212_1990` continues after line 4634. Later chunks must confirm all remaining payload blocks, the array terminator, and the matching `#endif`.
- The complete `from_ucs_size_jis_x0212_1990` table is outside this chunk and is needed to compare reverse speed and size variants.
- The final `_iconv_ccs_jis_x0212_1990` descriptor is outside this chunk. Later chunks must verify that it selects the correct forward and reverse arrays under all macro combinations.
- Runtime lookup functions are not in this generated table file. Their exact indexing rules for speed and size tables must be confirmed in shared iconv CCS implementation files.
