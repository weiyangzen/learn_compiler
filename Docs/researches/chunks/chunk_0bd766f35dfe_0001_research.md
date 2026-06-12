# Chunk Research: chunk_0bd766f35dfe_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/ksx1001.c`  
Line range: 1-4642

## Scope Summary

This chunk is the opening portion of an automatically generated Newlib iconv CCS table file for the `ksx1001` coded character set. It contains compile-time guards and includes, the complete forward mapping tables from 16-bit KS X 1001 codes to UCS-2/Unicode for both speed-optimized and size-optimized builds, and the beginning of the reverse speed-optimized mapping from UCS-2/Unicode back to KS X 1001.

The chunk does not contain normal executable functions. Its behavioral effect is through `static const __uint16_t` table objects selected later by the file-level `_iconv_ccs_ksx1001` descriptor and consumed by the generic table CES implementation.

## APIs and Symbols

- `to_ucs_speed_ksx1001[]` is declared at lines 24-25 under `ICONV_TO_UCS_CCS_KSX1001 && !TABLE_USE_SIZE_OPTIMIZATION`. It is a speed-optimized 16-bit KS X 1001 to UCS table.
- `to_ucs_size_ksx1001[]` is declared at lines 3008-3009 under `ICONV_TO_UCS_CCS_KSX1001 && TABLE_USE_SIZE_OPTIMIZATION`. It is the size-optimized equivalent forward table.
- `from_ucs_speed_ksx1001[]` starts at lines 4269-4270 under `ICONV_FROM_UCS_CCS_KSX1001 && !TABLE_USE_SIZE_OPTIMIZATION`. This chunk includes only the heading block and the first data blocks through part of block 38.
- The chunk includes `ccsbi.h`, and conditionally includes `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h` when either KS X 1001 direction is enabled.
- No externally visible function or descriptor is defined in this chunk. The public descriptor `_iconv_ccs_ksx1001` appears later in the file outside this line range.

## Table Layout and Control Flow

The control flow here is entirely preprocessor-driven:

- Lines 8-9 exclude the body unless at least one of `ICONV_TO_UCS_CCS_KSX1001` or `ICONV_FROM_UCS_CCS_KSX1001` is enabled.
- Lines 21-22 select the forward speed table when conversion to UCS is enabled and size optimization is not requested.
- Lines 3005-3006 select the forward size table when conversion to UCS is enabled and size optimization is requested.
- Lines 4266-4267 select the reverse speed table when conversion from UCS is enabled and size optimization is not requested.

The generic iconv table converter is expected to interpret these tables as follows:

- Speed-optimized 16-bit tables use a 256-entry heading block indexed by the high byte of the input code. A heading entry is either `INVBLK` for an unmapped high-byte page or an offset such as `0x0100`; the low byte is then added to the offset to locate the mapped value. This matches the `find_code_speed(code, tblp)` lookup shape used by `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`.
- Size-optimized 16-bit tables start with metadata: range count, unranged code count, and first unranged index. They then carry triples of `first code`, `last code`, and `array index`, followed by compact mapping arrays. The generic `find_code_size(code, tblp)` lookup binary-searches these ranges and falls back to unranged pairs.
- The table converter treats 16-bit encodings as big-endian when reading or writing bytes, so the 16-bit KS X 1001 values in these arrays correspond to byte pairs such as `0x2121`, `0x2221`, and so on.

## Forward Mapping Content

`to_ucs_speed_ksx1001[]` covers the complete speed-oriented KS X 1001 to UCS mapping within this chunk. The heading block maps valid KS X 1001 row high bytes to data block offsets and marks invalid rows with `INVBLK`. Data blocks are labeled by row-like comments such as:

- Block 34 at array index `0x0100`, beginning with punctuation and symbols such as `0x3000`, `0x3001`, `0x3002`, and mathematical symbols.
- Blocks 35-45, covering additional symbols, fullwidth ASCII, Hangul compatibility jamo, Roman numerals, Greek, box drawing, unit symbols, enclosed/circled forms, Japanese Hiragana/Katakana, and Cyrillic.
- Blocks 49-126, covering extensive Hangul syllable and Hanja mappings. Many unused slots remain `INVALC`.

`to_ucs_size_ksx1001[]` is the compact equivalent. Its metadata says there are `0x005D` ranges and `0x0000` unranged codes, with the first unranged-code index stored as `0x213D`. The visible range list starts at `0x2121-0x217E` and proceeds through KS X 1001 ranges up to `0x7D21-0x7D7E`. The generated comment at the end says `Unranged codes (93 codes)`, which appears inconsistent with the visible `0x0000` unranged-code-count field; this may be a generator-comment artifact or a convention requiring confirmation against the table generator or adjacent chunks.

## Reverse Mapping Content

`from_ucs_speed_ksx1001[]` begins in this chunk but is incomplete here. Its heading block maps UCS high-byte pages to reverse lookup blocks. The chunk includes:

- The reverse heading block at lines 4272 onward.
- Reverse blocks 1-5, then blocks 33-38 through line 4642.
- Examples of reverse entries mapping Unicode punctuation, enclosed alphanumerics, and other symbols back to KS X 1001 code values such as `0x222E`, `0x2234`, `0x2127`, and later `0x2621`-style values.

Line 4642 ends in the middle of block 38 at array index `0x0B00`; the rest of this block and most of `from_ucs_speed_ksx1001[]` are in later chunks.

## State and Data Dependencies

The tables are immutable static data. There is no mutable state, allocation, I/O, locking, or runtime branching in this chunk beyond preprocessor selection.

Important dependencies are:

- `__uint16_t` from the included system/Newlib headers.
- `INVBLK` and `INVALC` sentinel values from the iconv CCS headers. `INVBLK` marks an absent 256-code block in speed tables; `INVALC` marks an unmapped code point or invalid table slot.
- `TABLE_USE_SIZE_OPTIMIZATION`, `ICONV_TO_UCS_CCS_KSX1001`, and `ICONV_FROM_UCS_CCS_KSX1001` determine which arrays are compiled.
- The later `_iconv_ccs_ksx1001` descriptor must point at the correct table for each enabled direction and optimization mode.
- The generic table CES lookup routines in `iconv/ces/table.c` define the runtime interpretation of speed and size table layouts.

## Risks and Edge Cases

- Since this is generated data, hand edits risk corrupting positional offsets. A single missing or extra `__uint16_t` entry in a speed table changes all following lookups.
- The size table relies on consistent metadata and range offsets. The visible count/comment mismatch around `Unranged codes` should be treated carefully if regenerating or auditing table generation.
- The forward speed table is large: the comment reports 46080 bytes. Compiling both directions in speed mode uses substantial read-only data space; the size-optimized variant trades lookup speed for smaller data.
- `INVALC` is both a table sentinel and checked by the converter as an invalid character marker. If a real Unicode value or encoded value collided with the sentinel definition, lookups would be ambiguous; the sentinel definitions in shared headers are therefore part of the table contract.
- The chunk boundary splits `from_ucs_speed_ksx1001[]`. Any per-file analysis must merge this chunk with later chunks to validate reverse table completeness, closing braces, descriptor wiring, and reverse size-optimized data.

## Unresolved Cross-Chunk References

- The remainder of `from_ucs_speed_ksx1001[]` continues after line 4642 and must be examined in later chunks.
- `from_ucs_size_ksx1001[]` is outside this chunk.
- The exported `_iconv_ccs_ksx1001` descriptor is outside this chunk and must be checked to confirm which table pointers are exposed for each preprocessor configuration.
- The definitions of `INVBLK`, `INVALC`, table version constants, and optimization constants are in shared headers rather than this chunk.
- The generator that produced this file is not visible in this chunk; validating table provenance or regenerating the mapping requires cross-file/source-generation research.
