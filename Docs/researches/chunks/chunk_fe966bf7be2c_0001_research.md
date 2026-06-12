# Chunk Research: chunk_fe966bf7be2c_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane2.c`
Line range: 1-4633

## Scope

This chunk is the opening portion of an automatically generated Newlib iconv CCS table source for `cns11643_plane2`, used by EUC-TW conversions. It includes the generated-file banner, `ccsbi.h`, the outer preprocessor gate for `ICONV_TO_UCS_CCS_CNS11643_PLANE2` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE2`, and the local dependencies needed for built-in CCS table definitions.

The range contains complete definitions for both `cns11643_plane2 -> UCS` table variants:

- `to_ucs_speed_cns11643_plane2[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`.
- `to_ucs_size_cns11643_plane2[]`, guarded by `ICONV_TO_UCS_CCS_CNS11643_PLANE2 && TABLE_USE_SIZE_OPTIMIZATION`.

The range also contains the beginning of the `UCS -> cns11643_plane2` speed table:

- `from_ucs_speed_cns11643_plane2[]`, guarded by `ICONV_FROM_UCS_CCS_CNS11643_PLANE2 && !TABLE_USE_SIZE_OPTIMIZATION`.

The requested range ends in the middle of `from_ucs_speed_cns11643_plane2[]`: it includes the heading block, complete blocks 79 through 97, and the first 31 data rows of block 98. The final data row of block 98 begins at line 4634 and is outside this chunk, so the chunk is not a syntactically complete C unit by itself.

## APIs And Data Defined

- `to_ucs_speed_cns11643_plane2[]` is a `static const __uint16_t` speed-optimized 16-bit lookup table. Its comment declares a 42,496-byte table, meaning 21,248 `__uint16_t` entries. The visible heading block maps high-byte-style block selectors to table offsets: many entries are `INVBLK`, while valid selectors point to offsets from `0x0100` through `0x5200`. Blocks 34 through 115 then provide 256-entry blocks of Unicode scalar values or `INVALC`.
- `to_ucs_size_cns11643_plane2[]` is a `static const __uint16_t` size-optimized table. Its comment declares a 15,798-byte table, meaning 7,899 `__uint16_t` entries. The header starts with `0x0052` ranges, `0x0000` unranged codes, and first unranged index `0x1EDB`, followed by range descriptors and compacted mapping payload values.
- `from_ucs_speed_cns11643_plane2[]` is a `static const __uint16_t` speed-optimized reverse mapping from UCS code ranges back to CNS 11643 plane 2 code values. This chunk includes only the early portion of the array: heading block, blocks 79-97, and part of block 98.
- `INVBLK` and `INVALC` are not defined here; they come from `ccs.h` as `0xFFFF`. In this file, `INVBLK` marks absent 256-entry blocks in speed tables, and `INVALC` marks absent individual character mappings inside a present block.
- The table values are 16-bit data, not functions. In to-UCS tables, non-sentinel values are UCS code points such as `0x4E42`, `0x5322`, or `0x9F98`. In from-UCS tables, non-sentinel values are encoded CNS code values such as `0x212B`, `0x3B6D`, or `0x6159`.

## Control Flow

There is no runtime control flow inside the chunk. The only control structure is compile-time selection through preprocessor gates:

1. `ccsbi.h` decides whether `ICONV_TO_UCS_CCS_CNS11643_PLANE2` and/or `ICONV_FROM_UCS_CCS_CNS11643_PLANE2` are enabled, primarily from EUC-TW build configuration macros.
2. `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION` when size is preferred, including `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__`.
3. If to-UCS conversion is enabled, exactly one of the visible to-UCS arrays is compiled: the speed table without `TABLE_USE_SIZE_OPTIMIZATION`, or the compact range table with it.
4. If from-UCS conversion is enabled without size optimization, `from_ucs_speed_cns11643_plane2[]` begins compiling here, but its definition continues beyond the requested range.

At runtime, iconv table walkers use the selected table through the file's `iconv_ccs_t` descriptor, which is outside this chunk. For speed tables, consumers use the heading block to locate a 256-entry data block, then index within that block. For size tables, consumers use the range metadata and compact payload to find a mapping.

## State And Data Effects

- The chunk defines immutable static table data only. It allocates read-only conversion data in the object file when the corresponding feature macros select it.
- There is no mutable state, no I/O, and no direct memory allocation in this range.
- The data affects iconv conversion results for CNS 11643 plane 2. Incorrect entries would surface as wrong Unicode output for EUC-TW decoding or wrong CNS plane 2 output for EUC-TW encoding.
- Build size and lookup strategy depend on `TABLE_USE_SIZE_OPTIMIZATION`: speed tables trade a larger static footprint for direct indexed lookup, while size tables encode ranges and payloads compactly.
- The chunk-local `from_ucs_speed_cns11643_plane2[]` state is incomplete because the array continues after line 4633.

## Dependencies

- `ccsbi.h` provides generated built-in CCS enablement. It enables the CNS 11643 plane 2 to-UCS table for `_ICONV_FROM_ENCODING_EUC_TW` and the from-UCS table for `_ICONV_TO_ENCODING_EUC_TW`, unless external CCS tables are configured.
- `ccs.h` provides `iconv_ccs_t`, table type constants such as `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, and `TABLE_SPEED_OPTIMIZED`, the `TABLE_USE_SIZE_OPTIMIZATION` selection macro, and sentinel values `INVALC` and `INVBLK`.
- `ccsnames.h` supplies the `ICONV_CCS_CNS11643_PLANE2` string used by the descriptor later in the same file.
- `<_ansi.h>`, `<sys/types.h>`, and `<sys/param.h>` supply Newlib integer typedefs and byte/order-related configuration expected by the shared CCS table code.
- `ccsbi.c` registers `_iconv_ccs_cns11643_plane2` in the built-in CCS table list, but the descriptor itself is below this chunk.
- Neighbor generated tables for `cns11643_plane1.c` and `cns11643_plane14.c` participate in the same EUC-TW encoding family but are separate CCS planes.

## Risks And Invariants

- The primary invariant is exact generated-table fidelity. A single changed numeric literal can silently corrupt character conversion for a specific code point.
- `INVBLK` and `INVALC` both expand to `0xFFFF`, but they have different table-level meanings. Treating them as interchangeable during generation or review would obscure whether a whole block or one character slot is invalid.
- Speed-table heading entries must point to the correct 256-entry block offsets. If a heading value is wrong, an entire high-byte range can resolve through the wrong block.
- Size-table metadata must stay synchronized with the compact payload. The visible header says there are `0x0052` ranges and no unranged codes; consumers depend on those counts and indexes to parse the rest of the array.
- The file is generated and explicitly says not to edit it. Manual edits risk diverging from the generator's source mapping.
- The requested range ends before the final row of from-UCS speed block 98. Any chunk-local parser, syntax check, or array-length check over only lines 1-4633 will report an unterminated initializer even though the full file is complete.
- The later descriptor casts `static const __uint16_t *` tables to `(__uint16_t *)`; consumers must not mutate through those pointers even though the cast drops const qualification.

## Unresolved Cross-Chunk References

- The remaining row of `from_ucs_speed_cns11643_plane2[]` block 98 starts at line 4634, followed by block 99 and the rest of the reverse speed table through line 6683.
- The reverse size-optimized table `from_ucs_size_cns11643_plane2[]` begins later at line 6693 and is not visible in this chunk.
- The public `_iconv_ccs_cns11643_plane2` descriptor is below the table bodies at lines 11915-11945; this chunk cannot show exactly which table pointer is selected in a complete build.
- The generic iconv CCS lookup routines that interpret speed and size table formats are outside this file.
- The generator and original CNS 11643 mapping source are not present in this chunk, so the reason for individual invalid entries, missing blocks, duplicated Unicode/code values, or compact range boundaries must be verified against external generation inputs.
