# Chunk Research: chunk_297b269f1d14_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 1-4861

## Scope

This chunk is the opening generated portion of the Newlib iconv CCS table file for `cns11643_plane14`. It starts with the generated-file banner, includes the CCS dependency headers, opens the outer conditional for `ICONV_TO_UCS_CCS_CNS11643_PLANE14` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE14`, and then defines table data for both conversion directions.

The requested range contains all of the `cns11643_plane14 -> UCS` tables:

- `to_ucs_speed_cns11643_plane14[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE14 && !TABLE_USE_SIZE_OPTIMIZATION`, lines 21-2403.
- `to_ucs_size_cns11643_plane14[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE14 && TABLE_USE_SIZE_OPTIMIZATION`, lines 2411-4002.

It also contains the beginning of the reverse speed table:

- `from_ucs_speed_cns11643_plane14[]`, guarded by `ICONV_FROM_UCS_CCS_CNS11643_PLANE14 && !TABLE_USE_SIZE_OPTIMIZATION`, starting at line 4011 and continuing past this chunk.

The chunk ends inside `from_ucs_speed_cns11643_plane14[]`, around the data for `Block 103, Array index 0x1900`. It does not include the end of that array, the reverse size-optimized table, or the final `iconv_ccs_t` descriptor.

## APIs And Data Defined

- The chunk has no functions. Its API surface is generated `static const __uint16_t` table data selected by preprocessor macros.
- `to_ucs_speed_cns11643_plane14[]` is a 16-bit speed-optimized lookup table advertised as 36,864 bytes. It begins with a 256-entry heading block. Valid heading entries hold offsets such as `0x0100`, `0x0200`, and so on; empty high-byte blocks are marked with `INVBLK`.
- The speed table body is organized into 256-entry blocks labeled in comments, for example `Block 34, Array index 0x0100`, through the final visible `to_ucs_speed` closure before line 2405. Body entries map CNS11643 plane 14 two-byte codes to UCS-2 values, with unmapped slots marked by `INVALC`.
- `to_ucs_size_cns11643_plane14[]` is a 16-bit size-optimized lookup table advertised as 12,822 bytes. Its header values are `0x00DE` ranges, `0x01A6` unranged codes, and first unranged code index `0x15BF`.
- The size table stores a sorted range list of triples shaped as `first code, last code, array index`, followed by dense mapping data for those ranges and then explicit unranged `code,value` pairs. This layout matches the generic `find_code_size()` helper's expectations in `iconv/ces/table.c`.
- `from_ucs_speed_cns11643_plane14[]` starts the reverse UCS-to-CNS11643 plane 14 speed table advertised as 42,496 bytes. The visible heading block maps UCS high-byte groups beginning around `0x4E00` to block offsets, then the body maps UCS-2 code points back to CNS11643 plane 14 code values.
- The arrays depend on marker macros `INVALC` and `INVBLK`, both defined as `0xFFFF` in `ccs.h`. In context, `INVBLK` means an absent 256-code block in speed tables; `INVALC` means an individual unmapped code.

## Control Flow

This chunk has no executable control flow. Runtime conversion is table-driven through shared iconv CES code.

For CNS11643 plane 14 to UCS conversion, the later file descriptor `_iconv_ccs_cns11643_plane14` points `to_ucs` at either `to_ucs_speed_cns11643_plane14` or `to_ucs_size_cns11643_plane14`, depending on `TABLE_USE_SIZE_OPTIMIZATION`. `table_init_to_ucs()` in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` finds that descriptor by name, copies the table pointer and optimization kind into an `iconv_ccs_desc_t`, and `table_convert_to_ucs()` uses either `find_code_speed()` or `find_code_size()`.

For UCS to CNS11643 plane 14 conversion, this chunk only supplies the beginning of the speed table. When speed optimization is selected, the later descriptor points `from_ucs` at `from_ucs_speed_cns11643_plane14`; `table_convert_from_ucs()` then calls `find_code_speed()`. The complete table and descriptor are outside this range.

The speed-table lookup shape is two-level: `find_code_speed()` reads `tblp[code >> 8]` as a block offset, rejects `INVBLK`, then returns `tblp[(code & 0x00FF) + idx]`. The size-table lookup shape is binary search over range triples, with a fallback binary search over unranged pairs.

## State And Data Effects

- The arrays are immutable static data. The chunk allocates no memory, mutates no state, and performs no I/O.
- The data affects iconv state indirectly when `table_init_to_ucs()` or `table_init_from_ucs()` stores a selected array pointer in an `iconv_ccs_desc_t`.
- Conversion state is otherwise stateless for these table handlers: `table_get_mb_cur_max()` reports `bits / 8`, so this 16-bit CCS consumes or emits two bytes per mapped character.
- Valid mappings return UCS-2 values or CNS11643 plane 14 codes. `INVALC` results are treated by `table_convert_to_ucs()` and `table_convert_from_ucs()` as `ICONV_CES_INVALID_CHARACTER`.
- Output byte order for reverse table conversion is big-endian CCS byte order: `table_convert_from_ucs()` writes the high byte first and then the low byte.

## Dependencies

- `ccsbi.h` controls whether this file contributes any data at all. It defines `ICONV_TO_UCS_CCS_CNS11643_PLANE14` for `_ICONV_FROM_ENCODING_EUC_TW` and `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` for `_ICONV_TO_ENCODING_EUC_TW`, unless external CCS tables are enabled.
- `ccs.h` supplies `iconv_ccs_t`, `iconv_ccs_desc_t`, table type constants, optimization constants, and sentinel values `INVALC`/`INVBLK`.
- `ccsnames.h` supplies `ICONV_CCS_CNS11643_PLANE14`, the descriptor name used by the table-based CES lookup.
- `ccsbi.c` includes `_iconv_ccs_cns11643_plane14` in the built-in CCS registry when either direction macro is enabled.
- `ces/table.c` is the main generic consumer of this data through `table_init_to_ucs()`, `table_init_from_ucs()`, `table_convert_to_ucs()`, `table_convert_from_ucs()`, `find_code_speed()`, and `find_code_size()`.
- The broader EUC-TW CES path depends on CNS11643 plane tables as component CCS mappings; this chunk contributes only plane 14 table data, not EUC-TW byte-sequence parsing.

## Risks And Invariants

- This file is generated and explicitly says not to edit it. Manual edits risk breaking generated table alignment or making regeneration overwrite local changes.
- Speed tables require the heading-block offsets to match the body block positions exactly. A shifted value, removed item, or extra item can silently redirect every lookup in a high-byte block.
- Size tables require sorted, non-overlapping ranges and a correct `FIRST_UNRANGED_INDEX_INDEX` value. The visible `0x15BF` first-unranged index must match the actual position of the unranged `code,value` pairs.
- `INVBLK` and `INVALC` share the numeric value `0xFFFF` but have different structural meanings. Treating every `0xFFFF` uniformly during validation can miss block-level versus code-level corruption.
- The visible reverse table is incomplete in this chunk. Any validation of `from_ucs_speed_cns11643_plane14[]` must include later chunks before checking array size, block count, or descriptor reachability.
- Values are 16-bit. `table_convert_from_ucs()` rejects UCS values above `0xFFFF`, so mappings in this generated table cannot represent supplementary-plane Unicode code points.
- Compile-time macro selection changes which array is linked. Testing only speed builds misses `to_ucs_size_cns11643_plane14[]`; testing only size builds misses the speed tables visible here.
- The final descriptor later in the file casts array addresses to `__uint16_t *` despite the arrays being `static const __uint16_t`. Consumers treat them read-only, but the cast hides constness at the type boundary.

## Unresolved Cross-Chunk References

- `from_ucs_speed_cns11643_plane14[]` continues after line 4861 and closes at line 6756; the rest of its mappings and final structural validity are outside this chunk.
- `from_ucs_size_cns11643_plane14[]` starts later at line 6769 and is not visible here.
- `_iconv_ccs_cns11643_plane14`, the descriptor that exposes these arrays to the built-in CCS registry, is at the end of the file and outside this chunk.
- The outer `#if` opened near the top is closed only at the end of the file, outside this range.
- The generated source data or generator script that produced the CNS11643 plane 14 mappings is not visible here, so individual mapping correctness cannot be proven from this chunk alone.
