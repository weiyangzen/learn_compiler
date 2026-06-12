# Chunk Research: chunk_e147afcb711f_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/jis_x0212_1990.c`
Line range: 4635-10179

## Scope

This chunk covers generated JIS X 0212-1990 iconv CCS data, not handwritten conversion logic. It spans:

- The tail of `from_ucs_speed_jis_x0212_1990[]`, a 16-bit UCS-to-JIS speed-optimized table guarded by `ICONV_FROM_UCS_CCS_JIS_X0212_1990 && !TABLE_USE_SIZE_OPTIMIZATION`.
- The start and most of `from_ucs_size_jis_x0212_1990[]`, a 16-bit UCS-to-JIS size-optimized table guarded by `ICONV_FROM_UCS_CCS_JIS_X0212_1990 && TABLE_USE_SIZE_OPTIMIZATION`.

The chunk begins inside speed-table block 113 and ends inside the size-table unranged-code pair list. It does not include either table's declaration start for the speed table, the final end of the size table, or the exported `_iconv_ccs_jis_x0212_1990` descriptor.

## APIs And Data Structures

The visible static data is conditionally compiled and file-local:

- `from_ucs_speed_jis_x0212_1990[]`: closed in this chunk at line 6205. This chunk contains speed-table blocks 114 through 160 plus the tail of block 113. Each block is a 256-entry page addressed by a high-byte heading table emitted earlier in the same array.
- `from_ucs_size_jis_x0212_1990[]`: opened in this chunk at line 6218. Its first three words are table metadata: `0x01AA` ranges, `0x0E83` unranged codes, and first unranged-pair index `0x1047`.
- Size-table range descriptors: line 6224 onward lists triples of `first code`, `last code`, and payload `array index`.
- Size-table range payloads: after the range descriptor list, payload values are grouped by `/* Range ... */` comments. Values are JIS X 0212 codes or `INVALC`.
- Size-table unranged pairs: begin at line 7631 as `(UCS, JIS)` pairs. The chunk ends partway through these pairs at `0x82BA,0x574A`.

All values use `__uint16_t`, with `INVALC` and `INVBLK` defined in `ccs.h` as `0xFFFF`.

## Control Flow

There is no executable control flow in this chunk. Runtime control is supplied by `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`:

- `table_convert_from_ucs()` rejects UCS values above `0xFFFF`, dispatches 16-bit UCS-to-CCS lookups to `find_code_speed()` or `find_code_size()` depending on `iconv_ccs_desc_t.optimization`, and writes a two-byte big-endian CCS code on success.
- For speed tables, `find_code_speed()` uses the high byte of the UCS code to index the heading block, rejects `INVBLK`, then indexes the 256-entry data block with the low byte and rejects `INVALC`.
- For size tables, `find_code_size()` binary-searches the range descriptor triples first. If a range contains the UCS code, it returns the payload at `RANGE_INDEX(cur) + code - RANGE_LEFT(cur)`. If no range matches, it binary-searches the unranged `(UCS, CCS)` pair list starting at `tblp[FIRST_UNRANGED_INDEX_INDEX]`.

For this chunk, the key table-shape invariant is that every descriptor index and payload offset must remain consistent with the metadata words and with the generated physical array layout.

## State And Invariants

The data is immutable static state. It has no runtime mutation, allocation, or ownership transfer.

Important invariants visible here:

- Speed-table blocks are fixed-size 256-entry blocks. The block comments show block numbers 114 through 160 and array indices `0x2A00` through `0x5800`, matching the heading table offsets visible before this chunk.
- `INVBLK` is not used in this chunk's speed-table payload; missing mappings inside populated blocks use `INVALC`.
- The compact table header says there are `0x01AA` range descriptors and `0x0E83` unranged codes, with first unranged pair index `0x1047`.
- The final range payload ends at array index `0x1042` plus five entries for range `0x9FA1 - 0x9FA5`, so the first unranged index `0x1047` is consistent.
- Range descriptors and unranged UCS keys are sorted ascending, which is required by the binary searches in `find_code_size()`.
- `INVALC` inside a range payload marks an unmapped code point that lies inside an otherwise compacted range.

## Dependencies

Direct compile-time dependencies:

- `ccsbi.h` enables `ICONV_FROM_UCS_CCS_JIS_X0212_1990` for `_ICONV_TO_ENCODING_EUC_JP`.
- `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, `INVALC`, `INVBLK`, and the size-table indexes such as `RANGES_NUM_INDEX` and `FIRST_UNRANGED_INDEX_INDEX`.
- `ccsnames.h` provides the CCS name used by the descriptor outside this chunk.
- `<_ansi.h>`, `<sys/types.h>`, and `<sys/param.h>` provide fixed-width types and byte-order support through the wider iconv table system.

Runtime consumers:

- `ces/table.c` performs the actual lookup using `find_code_speed()` and `find_code_size()`.
- The `_iconv_ccs_jis_x0212_1990` descriptor after this chunk selects either `from_ucs_speed_jis_x0212_1990` or `from_ucs_size_jis_x0212_1990` depending on `TABLE_USE_SIZE_OPTIMIZATION`.
- `ccsbi.c` registers `_iconv_ccs_jis_x0212_1990` in the built-in CCS table list when JIS X 0212 support is enabled.

## Risks

- Manual edits are high risk because the file is generated and the table format depends on absolute array indexes embedded in comments and data.
- Any insertion, deletion, or incorrect value in the speed-table block region can shift the fixed 256-entry block layout and corrupt all later high-byte lookups.
- Any mismatch among size-table metadata, range descriptors, range payload indexes, and unranged-pair start index can make `find_code_size()` return wrong mappings or read unrelated table elements.
- Duplicate or unsorted ranges/unranged keys would break binary-search assumptions without any local validation in this file.
- `INVALC` shares the same numeric value as `INVBLK` (`0xFFFF`), so the meaning depends entirely on table context: block header versus code entry.
- The chunk boundary hides the start of `from_ucs_speed_jis_x0212_1990[]`, so block offsets in this chunk must be interpreted with the heading block from earlier lines.
- The chunk boundary also hides the end of `from_ucs_size_jis_x0212_1990[]`; the stated `0x0E83` unranged count cannot be fully validated from this slice alone.

## Unresolved Cross-Chunk References

- Earlier chunk lines define the start of `from_ucs_speed_jis_x0212_1990[]`, its heading block, and speed blocks before block 113. Those determine whether the block offsets used in this tail are reachable correctly.
- Later chunk lines continue the size-table unranged pair list from UCS `0x82BC` onward, close `from_ucs_size_jis_x0212_1990[]`, and define `_iconv_ccs_jis_x0212_1990`.
- The generated source header says not to edit this file, but the generation inputs and script output consistency are outside this chunk.
- The correctness of individual Unicode-to-JIS mappings is data-authoritative here but not independently derivable from this chunk; validation would need the source mapping data or generator.
