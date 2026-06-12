# Chunk Research: chunk_eddfd3eb2607_0003

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0212_1990.c`
Line range: 10180-11385

## Scope

This chunk covers the final 1,206 lines of the generated JIS X 0212-1990 iconv CCS table source. Lines 10180-11344 are the tail of the size-optimized UCS-to-JIS X 0212 mapping array `from_ucs_size_jis_x0212_1990[]`. Lines 11346-11385 close that conditional table block and define the exported CCS descriptor `_iconv_ccs_jis_x0212_1990`.

## APIs and Data Structures

- `from_ucs_size_jis_x0212_1990[]`: this chunk contains 1,164 two-word unranged mapping entries in the form `<UCS code point>, <jis_x0212_1990 code>`. The visible UCS key range starts at `0x824F` and ends at `0x9F9E`; the corresponding JIS values start at `0x5723` and end at `0x6D5F`.
- `_iconv_ccs_jis_x0212_1990`: exported `const iconv_ccs_t` descriptor. It advertises `TABLE_VERSION_1`, `ICONV_CCS_JIS_X0212_1990`, and `TABLE_16BIT`, then wires from-UCS and to-UCS lookup table pointers according to compile-time flags.
- Referenced table variants not defined in this chunk include `from_ucs_speed_jis_x0212_1990`, `to_ucs_size_jis_x0212_1990`, and `to_ucs_speed_jis_x0212_1990`.

## Control Flow

There is no executable function control flow in this chunk. Runtime behavior is data-driven through the `iconv_ccs_t` descriptor:

- If `ICONV_FROM_UCS_CCS_JIS_X0212_1990` and `TABLE_USE_SIZE_OPTIMIZATION` are defined, the descriptor marks the from-UCS side as `TABLE_SIZE_OPTIMIZED` and points at `from_ucs_size_jis_x0212_1990`.
- If `ICONV_FROM_UCS_CCS_JIS_X0212_1990` is defined without `TABLE_USE_SIZE_OPTIMIZATION`, it marks the from-UCS side as `TABLE_SPEED_OPTIMIZED` and points at `from_ucs_speed_jis_x0212_1990`.
- If from-UCS support is not compiled in, the descriptor still records `TABLE_SPEED_OPTIMIZED` but stores a `NULL` from-UCS table pointer.
- The to-UCS half follows the same conditional structure with `ICONV_TO_UCS_CCS_JIS_X0212_1990`, choosing `to_ucs_size_jis_x0212_1990`, `to_ucs_speed_jis_x0212_1990`, or `NULL`.

## State and Invariants

- The source is generated and contains static constant lookup data; there is no mutable state in this chunk.
- The size-optimized reverse table relies on header metadata from earlier lines: range count `0x01AA`, unranged-code count `0x0E83`, and first unranged-code index `0x1047`. Every visible data row is annotated with `Array index: 0x1047`, indicating it belongs to the unranged tail that follows the ranges list.
- Entries in this chunk are sorted by UCS code point, which is likely required by the size-optimized lookup algorithm in the generic CCS implementation.
- JIS values are encoded as 16-bit row/cell values in the valid-looking JIS X 0212 plane range, with gaps preserved by omitting unmapped UCS values rather than inserting invalid sentinels.

## Dependencies

- Header dependencies are outside this line range but required by the visible descriptor and table types: `ccsbi.h`, `_ansi.h`, `sys/types.h`, `sys/param.h`, `ccs.h`, and `ccsnames.h`.
- Type and macro dependencies visible in this chunk include `iconv_ccs_t`, `__uint16_t`, `TABLE_VERSION_1`, `ICONV_CCS_JIS_X0212_1990`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, and `TABLE_SPEED_OPTIMIZED`.
- The descriptor depends on compile-time feature macros `ICONV_FROM_UCS_CCS_JIS_X0212_1990`, `ICONV_TO_UCS_CCS_JIS_X0212_1990`, and `TABLE_USE_SIZE_OPTIMIZATION`.
- Consumers depend on the generic iconv CCS machinery understanding the `iconv_ccs_t` layout and interpreting size-optimized arrays using the range metadata that appears before this chunk.

## Risks

- This chunk is generated table data; manual edits can silently corrupt character conversion results without producing syntax errors.
- The `from_ucs_size_jis_x0212_1990` tail is only meaningful together with the earlier range metadata and preceding entries. A bad split, missing value, or ordering violation in any chunk can break binary or indexed lookup behavior.
- The descriptor casts addresses of arrays to `(__uint16_t *)`, dropping `const` from static const arrays. That appears to match existing iconv CCS APIs, but it relies on consumers not mutating table memory.
- The descriptor fallback uses `TABLE_SPEED_OPTIMIZED` with `NULL` table pointers when a direction is disabled. Generic consumers must check the pointer or direction availability rather than assuming a non-null speed table.
- A nearby comment for the size-optimized to-UCS branch says "speed-optimized table"; this appears to be a generated comment mismatch, not a behavior issue.

## Unresolved Cross-Chunk References

- The beginning of `from_ucs_size_jis_x0212_1990[]`, including its full ranges list and earlier unranged entries, is outside this chunk and must be checked to validate the `0x1047` index and `0x0E83` unranged count.
- The lookup algorithms that consume `TABLE_SIZE_OPTIMIZED` and `TABLE_SPEED_OPTIMIZED` are not in this source file; confirming search requirements and error handling requires the generic CCS implementation.
- The speed-optimized reverse table and both to-UCS tables are referenced by the descriptor but defined earlier in the file.
- The public declaration or registration path for `_iconv_ccs_jis_x0212_1990` is outside this chunk, likely through `ccsnames.h` or the surrounding iconv CCS registry.
