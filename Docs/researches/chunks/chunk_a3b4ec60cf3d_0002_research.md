# Chunk Research: chunk_a3b4ec60cf3d_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/big5.c`
Line range: 4644-9354

## Scope

This chunk is a generated data slice of Newlib's built-in Big5 CCS tables. It starts in the middle of the `to_ucs_size_big5[]` initializer, crosses the declaration and full body of `from_ucs_speed_big5[]`, and ends in the middle of the `from_ucs_size_big5[]` initializer.

There are no hand-written conversion functions in this range. Runtime behavior is provided by generic table code in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`; this chunk supplies static `__uint16_t` lookup data and build-configuration boundaries for that generic code.

## APIs And Data Defined

- Lines 4644-5083 finish the visible tail of `static const __uint16_t to_ucs_size_big5[]`, the size-optimized Big5-to-UCS table that began before this chunk at line 2976.
- Lines 5085-5093 close the size-optimized `ICONV_TO_UCS_CCS_BIG5` block and open the speed-optimized `ICONV_FROM_UCS_CCS_BIG5` block.
- Lines 5095-8398 define the complete `static const __uint16_t from_ucs_speed_big5[]` array, guarded by `ICONV_FROM_UCS_CCS_BIG5 && !TABLE_USE_SIZE_OPTIMIZATION`.
- Lines 8400-8408 close the speed table block and open the size-optimized UCS-to-Big5 block.
- Lines 8410-9354 define the beginning of `static const __uint16_t from_ucs_size_big5[]`, guarded by `ICONV_FROM_UCS_CCS_BIG5 && TABLE_USE_SIZE_OPTIMIZATION`; the array continues after this chunk.

The visible table formats are:

- `to_ucs_size_big5[]`: range payload entries mapping Big5 code ranges to UCS values. This chunk begins inside the `0xE5A1-0xE5FE` range payload, then covers later Big5 ranges including `0xE640-0xF9D5`, and closes the array.
- `from_ucs_speed_big5[]`: speed table with a 256-entry heading block keyed by the high byte of a UCS-2 code. Non-empty heading entries point to 256-entry blocks; `INVBLK` marks an absent block and `INVALC` marks an unmappable code point.
- `from_ucs_size_big5[]`: compact table header followed by range triples and range payloads. The header declares `0x0235` range records, `0x02F3` unranged records, and first unranged index `0x45C8`. The visible range list begins at `0x02C7-0x02CB` and proceeds through many symbol, kana, bopomofo, and CJK ranges. The visible range payloads begin at line 8982 and end mid-range for `0x56BC-0x56CD`.

## Control Flow

This chunk contains no executable control flow. Its data is selected at compile time by preprocessor configuration:

- For Big5-to-UCS with size optimization, `_iconv_ccs_big5` later points at `to_ucs_size_big5[]`.
- For UCS-to-Big5 without size optimization, `_iconv_ccs_big5` later points at `from_ucs_speed_big5[]`.
- For UCS-to-Big5 with size optimization, `_iconv_ccs_big5` later points at `from_ucs_size_big5[]`.

At runtime, `table_init_from_ucs()` or `table_init_to_ucs()` finds the built-in Big5 descriptor, stores the table pointer plus its optimization type in `iconv_ccs_desc_t`, and conversion calls dispatch to `find_code_speed()` or `find_code_size()`.

For `from_ucs_speed_big5[]`, `find_code_speed()` indexes the heading block with `code >> 8`, rejects `INVBLK`, then indexes `(code & 0x00FF) + block_offset`. For `from_ucs_size_big5[]` and `to_ucs_size_big5[]`, `find_code_size()` binary-searches the range triples first, then the unranged pairs if present.

## State And Data Effects

- The arrays are `static const`; they have no mutable state and perform no direct memory, file, or I/O effects.
- State changes occur only when generic conversion code reads these arrays and advances caller-owned input/output buffer pointers.
- `from_ucs_speed_big5[]` and `from_ucs_size_big5[]` return 16-bit Big5 code units. Generic table conversion writes them as two output bytes, high byte first.
- `to_ucs_size_big5[]` returns 16-bit UCS values for two-byte Big5 input. `INVALC` entries cause the generic converter to report an invalid character.
- `0xFFFD` appears both as a mapped Unicode replacement character in some table payloads and as an actual lookup key/value in the Big5 mapping data. It must not be confused with `INVALC`, which is `0xFFFF`.

## Dependencies

- `ccs.h` defines `INVALC`, `INVBLK`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and the size-table indexes (`RANGES_NUM_INDEX`, `UNRANGED_NUM_INDEX`, `FIRST_UNRANGED_INDEX_INDEX`, `FIRST_RANGE_INDEX`).
- `ccsbi.h` declares `_iconv_ccs_big5`; `ccsbi.c` registers it in the global built-in CCS table list.
- `ccsnames.h` supplies the `ICONV_CCS_BIG5` encoding name used by the descriptor outside this chunk.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` interprets these tables through `table_init_from_ucs()`, `table_init_to_ucs()`, `table_convert_from_ucs()`, `table_convert_to_ucs()`, `find_code_speed()`, and `find_code_size()`.
- Correct inclusion depends on build macros: `ICONV_TO_UCS_CCS_BIG5`, `ICONV_FROM_UCS_CCS_BIG5`, and `TABLE_USE_SIZE_OPTIMIZATION`, the latter derived from `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`.

## Risks And Invariants

- Numeric ordering is critical. Size-optimized range triples and unranged pairs must remain sorted for `find_code_size()` binary search to work.
- Range payload offsets must match the advertised array indexes. A shifted value in any preceding range corrupts all subsequent mappings without causing a compile error.
- The chunk begins and ends mid-array content. Local validation cannot prove the complete `to_ucs_size_big5[]` or `from_ucs_size_big5[]` layout without adjacent chunks.
- `INVBLK` and `INVALC` both expand to `0xFFFF` but have different table-layout meanings: empty heading block versus invalid code entry.
- The speed table assumes exactly 256 heading entries and 256-entry data blocks. Any missing or extra initializer in `from_ucs_speed_big5[]` changes high-byte block alignment.
- The source is generated and explicitly says not to edit it. Manual edits risk divergence from the generator's authoritative mapping data.

## Unresolved Cross-Chunk References

- Lines before 4644 contain the start of `to_ucs_size_big5[]`, its header, all range triples, and earlier range payloads. This chunk cannot independently verify its declared range count or first payload offset.
- Lines after 9354 contain the remainder of the `0x56BC-0x56CD` `from_ucs_size_big5[]` payload, later range payloads, all unranged UCS-to-Big5 pairs, and the array close.
- The final `_iconv_ccs_big5` descriptor is outside this chunk at the end of the file; it is the public object that exposes these static arrays to the iconv table subsystem.
- The generation source for Big5 mappings is not visible here, so Unicode/Big5 mapping correctness can only be treated as generated table data, not independently derived.
