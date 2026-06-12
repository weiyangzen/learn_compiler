# Chunk Research: chunk_cfcb3bb742c4_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0208_1990.c`
Line range: 9912-12161

## Scope

This chunk is the final slice of the generated JIS X 0208:1990 CCS table source. It begins in the middle of the `from_ucs_size_jis_x0208_1990[]` static `__uint16_t` initializer and continues through the end of that table, its closing conditional compilation guard, and the exported `_iconv_ccs_jis_x0208_1990` descriptor.

The data portion in this range is an unranged-code section for the size-optimized UCS-to-JIS conversion table. Each visible mapping entry is shaped as a pair of 16-bit values: Unicode code point first, then the encoded JIS X 0208 code value. The first visible pair is `0x6BCD,0x4A6C`; the last table pairs are `0xFFE3,0x2131` and `0xFFE5,0x216F`.

## APIs And Data Defined

- `from_ucs_size_jis_x0208_1990[]` is completed in this chunk. Its definition starts earlier at line 6804 and is compiled only when both `ICONV_FROM_UCS_CCS_JIS_X0208_1990` and `TABLE_USE_SIZE_OPTIMIZATION` are defined.
- The chunk contains 2,208 visible unranged mapping-pair lines with comments of the form `/* Array index: 0x1572 */`. These comments refer back to the table header's first-unranged-pair index, not to a changing per-line index.
- The visible mappings cover Unicode values from the tail of the CJK radical/kanji area around `0x6BCD` through later CJK ideographs, compatibility/fullwidth values, and the final fullwidth currency/overline entries. The encoded targets are JIS two-byte row/cell-style values such as `0x4A6C`, `0x737E`, `0x2131`, and `0x216F`.
- The exported public object `_iconv_ccs_jis_x0208_1990` is defined as a `const iconv_ccs_t`. It supplies table version `TABLE_VERSION_1`, CCS name `ICONV_CCS_JIS_X0208_1990`, bit width `TABLE_16BIT`, and conditional pointers to the available UCS-to-CCS and CCS-to-UCS tables.
- Depending on preprocessor macros, the descriptor's `from_ucs` side points to `from_ucs_size_jis_x0208_1990`, `from_ucs_speed_jis_x0208_1990`, or `NULL`. Its `to_ucs` side similarly points to `to_ucs_size_jis_x0208_1990`, `to_ucs_speed_jis_x0208_1990`, or `NULL`.

## Control Flow

There is no runtime control flow in the mapping-table entries themselves. They are immutable generated data consumed by the iconv CCS lookup routines elsewhere.

The descriptor at the end encodes compile-time control flow through `#if` / `#elif` / `#else` branches:

- If `ICONV_FROM_UCS_CCS_JIS_X0208_1990` is enabled and `TABLE_USE_SIZE_OPTIMIZATION` is enabled, the UCS-to-JIS table type is `TABLE_SIZE_OPTIMIZED` and the table pointer is `from_ucs_size_jis_x0208_1990`.
- If `ICONV_FROM_UCS_CCS_JIS_X0208_1990` is enabled without size optimization, the type is `TABLE_SPEED_OPTIMIZED` and the pointer is `from_ucs_speed_jis_x0208_1990`.
- If the from-UCS direction is not compiled in, the descriptor still marks the slot as `TABLE_SPEED_OPTIMIZED` but stores a `NULL` pointer.
- The same pattern is repeated for the JIS-to-UCS direction using `ICONV_TO_UCS_CCS_JIS_X0208_1990`.

At runtime, consumers do not branch through this source chunk directly; they inspect the descriptor fields selected by the preprocessor and pass the selected table pointer and optimization type to generic CCS conversion logic.

## State And Data Effects

- All visible table data is `static const`; it has internal linkage, read-only storage intent, and no mutable state.
- `_iconv_ccs_jis_x0208_1990` is `const` with external linkage and is the visible registration object for this CCS table.
- The mapping pairs affect conversion results for Unicode characters in this chunk's covered range. A single corrupted pair would make UCS-to-JIS conversion return the wrong two-byte JIS code or fail to find the intended mapping, depending on the lookup implementation.
- The table ordering appears sorted by Unicode code point in the visible range. Size-optimized lookup code likely depends on the earlier range list and unranged section being coherent with the header counts and indexes.
- The final `#endif` closes the file-level conditional that excludes the entire table and descriptor when neither conversion direction is enabled.

## Dependencies

- This chunk depends on declarations and macros from the top of the file: `ccsbi.h`, `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h`.
- `__uint16_t`, `iconv_ccs_t`, `TABLE_VERSION_1`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, and `TABLE_SPEED_OPTIMIZED` are defined through the included Newlib/iconv headers.
- `ICONV_CCS_JIS_X0208_1990` comes from the CCS names header and is stored in the descriptor's `name` field.
- The preprocessor gates are established by build configuration and `ccsbi.h`, especially `_ICONV_FROM_ENCODING_EUC_JP`, `_ICONV_TO_ENCODING_EUC_JP`, `PREFER_SIZE_OVER_SPEED`, and `__OPTIMIZE_SIZE__`.
- The descriptor references arrays outside this chunk: `from_ucs_speed_jis_x0208_1990`, `to_ucs_size_jis_x0208_1990`, and `to_ucs_speed_jis_x0208_1990` are defined earlier in this same generated file under their own guards.
- Runtime interpretation depends on generic iconv CCS code outside this file that knows how to parse speed-optimized and size-optimized 16-bit table layouts.

## Risks And Invariants

- Generated table fidelity is the central invariant. Manual edits to any numeric pair can silently change character conversion behavior.
- The size-optimized table header earlier in the file declares `0x0E1F` unranged codes and first unranged code index `0x1572`; the entries in this chunk are only the tail of that larger section. Count or ordering checks must include the preceding chunk.
- The chunk starts mid-array. It is not syntactically meaningful by itself and relies on the opening initializer and header fields from earlier lines.
- The chunk also contains the exported descriptor. A bad preprocessor branch, wrong optimization type, or mismatched pointer would compile but cause generic lookup code to parse the table with the wrong format.
- The descriptor casts array addresses to `(__uint16_t *)`, dropping `const` qualification from the referenced static arrays. This follows the local generated pattern but weakens type protection if a consumer writes through the pointer.
- `NULL` table pointers are legitimate when a conversion direction is disabled. Callers must respect descriptor availability and not assume both directions are present.
- The comments use a fixed `Array index: 0x1572` throughout the unranged section. Tools must not infer that every pair has the same actual element index.

## Unresolved Cross-Chunk References

- The start of `from_ucs_size_jis_x0208_1990[]`, including range count, unranged count, first-unranged index, range triples, and the first unranged mappings, is before this chunk.
- The lookup routines that consume `iconv_ccs_t` descriptors and implement size-optimized table search are outside this source range.
- The speed-optimized from-UCS table and both to-UCS tables are referenced by the descriptor but defined in earlier chunks.
- The `_iconv_ccs[]` registry that likely exposes `_iconv_ccs_jis_x0208_1990` to iconv open/lookup code is outside this file or outside this requested range.
- The generator input for the JIS X 0208:1990 mapping is not visible here, so exact mapping authority must be checked against generated-source provenance rather than this chunk alone.
