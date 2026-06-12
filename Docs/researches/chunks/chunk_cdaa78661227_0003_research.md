# Chunk Research: chunk_cdaa78661227_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c`  
Line range: 9355-12615

## Scope

This chunk is the final portion of the generated Big5 CCS table file. It starts in the middle of the `from_ucs_size_big5[]` initializer and continues through the end of that size-optimized UCS-to-Big5 table, then defines the exported `_iconv_ccs_big5` descriptor used by Newlib iconv to locate the built-in Big5 conversion tables.

The chunk is data-heavy and contains no executable conversion routine of its own. Runtime behavior is supplied by the shared table conversion code in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`, while this chunk provides mapping payloads and descriptor wiring.

## APIs And Exported Symbols

- `from_ucs_size_big5[]` is a `static const __uint16_t` table that began before this chunk under:
  - `#if defined (ICONV_FROM_UCS_CCS_BIG5) && defined (TABLE_USE_SIZE_OPTIMIZATION)`
  - Its header, range metadata, and early range mappings are outside this chunk.
- `_iconv_ccs_big5` is the only exported symbol visible in this chunk:
  - Type: `const iconv_ccs_t`.
  - Fields set here:
    - `TABLE_VERSION_1`
    - `ICONV_CCS_BIG5`
    - `TABLE_16BIT`
    - UCS-to-Big5 optimization kind and table pointer.
    - Big5-to-UCS optimization kind and table pointer.
  - It conditionally points at one of `from_ucs_size_big5`, `from_ucs_speed_big5`, or `NULL` for UCS-to-Big5.
  - It conditionally points at one of `to_ucs_size_big5`, `to_ucs_speed_big5`, or `NULL` for Big5-to-UCS.

The descriptor is registered elsewhere through `_iconv_ccs[]` in `ccsbi.c`, and the extern declaration is generated in `ccsbi.h`.

## Table Layout In This Chunk

The first part of the chunk continues the range-value payload for `from_ucs_size_big5[]`. The size-optimized table format is defined by `ccs.h`:

- index 0: number of ranges
- index 1: number of unranged code pairs
- index 2: first unranged pair index
- from index 3: triples of `range_left`, `range_right`, and payload array index
- after the range metadata: contiguous mapping values for each range
- after the range payloads: sorted unranged `(UCS, Big5)` pairs

Within this chunk:

- Line 9355 is the final two values for the preceding range `0x56BC-0x56CD`, whose comment starts before this chunk. This is a cross-chunk boundary inside one range payload.
- Lines 9356-11817 contain range mapping payloads for 478 range comments visible in this chunk, beginning with `0x56DA-0x56EB` and ending with `0xFF3F-0xFF5D`.
- Lines 11818-12573 contain the `Unranged codes (565 codes)` section visible in this chunk. Each entry is a sorted UCS code point paired with the Big5 code emitted for that UCS input.
- Line 12574 closes `from_ucs_size_big5[]`.
- Line 12576 closes the `ICONV_FROM_UCS_CCS_BIG5 && TABLE_USE_SIZE_OPTIMIZATION` preprocessor block.
- Lines 12582-12612 define `_iconv_ccs_big5`.
- Line 12614 closes the outer Big5 CCS inclusion guard.

`INVALC` appears throughout the range payload. In this table context it is the invalid-code marker `0xFFFF`, so a range can preserve dense indexing while marking individual Unicode code points as unmappable to Big5.

## Control Flow

There is no ordinary branch or loop in this chunk, but compile-time control flow is important:

- If neither `ICONV_TO_UCS_CCS_BIG5` nor `ICONV_FROM_UCS_CCS_BIG5` is defined, the whole file content is excluded.
- If UCS-to-Big5 and `TABLE_USE_SIZE_OPTIMIZATION` are enabled, this chunk contributes the tail of `from_ucs_size_big5[]` and the descriptor points `_iconv_ccs_big5.from_ucs` at it with `TABLE_SIZE_OPTIMIZED`.
- If UCS-to-Big5 is enabled without size optimization, the descriptor points at `from_ucs_speed_big5[]`, which is defined earlier in the file.
- If UCS-to-Big5 is disabled, the descriptor's `from_ucs` pointer is `NULL`.
- The same pattern is used for Big5-to-UCS through `to_ucs_size_big5[]`, `to_ucs_speed_big5[]`, or `NULL`.

At runtime, `table_init_from_ucs()` or `table_init_to_ucs()` searches `_iconv_ccs[]` by encoding name and copies the relevant pointer and optimization type into an `iconv_ccs_desc_t`. Conversion then dispatches to `find_code_size()` for these size-optimized tables or `find_code_speed()` for speed-optimized tables.

For the size-optimized UCS-to-Big5 table completed here, `find_code_size()` binary-searches the range triples first. If the requested UCS code falls inside a range, it indexes the range payload at `range_index + code - range_left`. If no range matches, it binary-searches the unranged `(code, value)` pairs. `INVALC` results are reported as invalid characters by the caller.

## State

All state in this chunk is static, immutable table data:

- `from_ucs_size_big5[]` is file-local and read-only.
- `_iconv_ccs_big5` is a global constant descriptor.

No mutable globals, heap allocations, locks, file descriptors, or conversion state are introduced here. Per-conversion mutable state is allocated by the shared table CES handlers outside this file.

The semantic state carried by the table is the Big5 repertoire mapping:

- Range payloads encode many UCS-to-Big5 mappings compactly.
- `INVALC` placeholders encode unmappable points inside otherwise dense ranges.
- Unranged pairs encode sparse mappings outside the dense range set, including punctuation, compatibility characters, and high Unicode compatibility/CJK code points.

## Dependencies

This chunk depends on definitions and data outside the line range:

- `ccs.h` supplies:
  - `iconv_ccs_t`
  - `TABLE_VERSION_1`
  - `TABLE_16BIT`
  - `TABLE_SIZE_OPTIMIZED`
  - `TABLE_SPEED_OPTIMIZED`
  - `INVALC`
  - size-table index constants consumed by shared lookup code.
- `ccsnames.h` maps `ICONV_CCS_BIG5` to the Big5 encoding name constant.
- `ccsbi.h` controls whether `ICONV_TO_UCS_CCS_BIG5` and `ICONV_FROM_UCS_CCS_BIG5` are defined from configured encodings and declares `_iconv_ccs_big5`.
- Earlier chunks of this same file define:
  - `to_ucs_speed_big5[]`
  - `to_ucs_size_big5[]`
  - `from_ucs_speed_big5[]`
  - the header, range directory, and early payload for `from_ucs_size_big5[]`.
- `ccsbi.c` includes `_iconv_ccs_big5` in the global built-in CCS list when the Big5 macros are enabled.
- `ces/table.c` contains the conversion algorithms that interpret these arrays.

## Risks

- The line range begins inside an array payload, so a chunk-only review cannot validate the full `from_ucs_size_big5[]` header values against the actual count and offsets of every range and unranged pair.
- Size-optimized tables rely on strict internal consistency: range metadata, payload indices, sorted range order, sorted unranged pairs, and `FIRST_UNRANGED_INDEX_INDEX` must agree. A single wrong value can cause incorrect conversion or an out-of-bounds table read in the shared lookup routine.
- The descriptor casts array addresses with `(__uint16_t *)&array`, discarding `const` through the cast even though the destination struct field is `const __uint16_t *`. This is consistent with generated files in this directory but is type-awkward.
- Some comments in the descriptor say "speed-optimized table" for size-optimized Big5-to-UCS pointer selection. That appears to be a generated comment mismatch, not a behavioral bug, because the selected optimization enum is `TABLE_SIZE_OPTIMIZED`.
- The table encodes only 16-bit UCS values. The shared converter rejects `in > 0xFFFF`, so supplementary Unicode code points cannot be represented through this CCS table.
- Duplicate or ambiguous Unicode-to-Big5 mappings cannot be evaluated from this chunk alone; generated data may choose one representative Big5 code where the reverse table has multiple equivalent or compatibility mappings.

## Unresolved Cross-Chunk References

- The beginning of `from_ucs_size_big5[]` at lines 8410-9354 is needed to validate:
  - range count `0x0235`
  - unranged count `0x02F3`
  - first unranged index `0x45C8`
  - all range triples that point into payload values in this chunk.
- The range `0x56BC-0x56CD` starts before this chunk and ends at line 9355, so its full mapping cannot be reviewed from this chunk alone.
- The speed-optimized UCS-to-Big5 table and both Big5-to-UCS tables are referenced by `_iconv_ccs_big5` but defined earlier.
- The actual encoding-name values behind `ICONV_CCS_BIG5` and the built-in registration order are outside this file in generated support headers/source.
- Correctness against Big5 standards or vendor mapping policy requires the table-generation source or upstream mapping data, which is not visible in this chunk.
