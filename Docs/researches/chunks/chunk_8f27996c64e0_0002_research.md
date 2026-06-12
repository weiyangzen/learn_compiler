# Chunk Research: chunk_8f27996c64e0_0002

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`
Line range: 4631-10122

## Scope

This chunk is generated Newlib iconv CCS mapping data for `cns11643_plane1`. It contains no callable functions and no hand-written conversion logic. The visible data is part of the UCS-to-CNS direction only, split across the compile-time speed-optimized and size-optimized table variants.

The first portion, lines 4631-6358, is inside `from_ucs_speed_cns11643_plane1[]`, the speed-optimized `static const __uint16_t` table selected when `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined. The requested range starts mid-table in the preceding block and continues through blocks 111-160 plus blocks 255-256, then closes the array and its conditional.

The second portion, lines 6367-10122, begins `from_ucs_size_cns11643_plane1[]`, the size-optimized `static const __uint16_t` table selected when both `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` are defined. It includes the size-table header, the full range directory, range payload values, and the beginning through midsection of the unranged two-word mapping list.

## APIs And Exports

This chunk defines internal table storage, not public C APIs:

- `from_ucs_speed_cns11643_plane1[]`: a dense two-level lookup table for UCS-to-CNS conversion.
- `from_ucs_size_cns11643_plane1[]`: a compact lookup table encoding sorted UCS ranges plus explicit unranged UCS/code pairs.

Both arrays are `static const __uint16_t`, so they are file-local data objects. They become externally reachable only through the file-level `_iconv_ccs_cns11643_plane1` descriptor outside this chunk, which conditionally stores a `(__uint16_t *)` pointer to one of these arrays.

The values in the arrays are CNS 11643 plane 1 codes such as `0x6047`, `0x6D49`, `0x2266`, and `0x615D`, Unicode scalar values used as keys in comments or pair records, and sentinel constants `INVBLK` and `INVALC` for invalid blocks or invalid code points. The sentinel definitions and lookup interpretation are supplied by the surrounding iconv CCS support headers and runtime.

## Control Flow

There is no executable branch or loop in this chunk. The control flow is data-driven and belongs to the generic iconv CCS lookup code:

- In speed mode, the converter uses a UCS input code to select a high-byte block from the heading block and then index a 256-entry block. `INVBLK` means the high-byte block is absent. `INVALC` means the selected low-byte slot does not map to CNS plane 1.
- In size mode, the converter reads the first three words as metadata: `0x017D` ranges, `0x0DA3` unranged codes, and first unranged-code index `0x0FCB`. It then searches the range directory, indexes into the range payload area, and falls back to the unranged `(UCS, CNS)` pair list for sparse mappings.
- The range-directory entries have the form `(first UCS, last UCS, payload array index)`. For example, visible range entries include `0x02C7-0x02CB -> 0x047A`, `0x610D-0x610F -> 0x089D`, and many CJK ranges up through the later range payloads.
- The unranged list entries have the form `(UCS code, CNS code)` and are marked with comments such as `/* Array index: 0x0FCB */`. In this chunk the visible unranged pairs begin at `0x00A7 -> 0x2170` and continue through `0x8431 -> 0x6630` before the requested range ends.

## State And Data Layout

The speed table portion begins in the tail of block 110 and then covers block comments:

- `Block 111, Array index 0x2E00` through `Block 160, Array index 0x5F00`.
- `Block 255, Array index 0x6000`.
- `Block 256, Array index 0x6100`.

Each speed block is a 256-entry table segment. Entries are CNS codes where a UCS code maps, or `INVALC` for holes. The block comments identify the UCS high-byte block being represented. For instance, `Block 111` covers UCS values in the `0x6Fxx` neighborhood, while later blocks cover progressively higher UCS planes/blocks represented by the generated table. The final visible speed block has compatibility/fullwidth mappings such as `0xFFE0 -> 0x2266`, `0xFFE1 -> 0x2267`, and `0xFFE5 -> 0x2264` encoded by their low-byte positions in block 256.

The size table starts with a compact metadata header:

- `0x017D` range records.
- `0x0DA3` unranged code records.
- `0x0FCB` as the first array index for unranged records.

The range directory occupies the beginning of `from_ucs_size_cns11643_plane1[]`, with one three-word record per range. The requested chunk includes the complete directory and the corresponding payload runs for many ranges. Range payloads are dense CNS-code sequences keyed by consecutive UCS values and can include `INVALC` holes for unmapped UCS values inside a broader range.

The unranged section begins at line 7678 and is a sorted list of sparse two-word pairs. It first covers punctuation, mathematical symbols, drawing glyphs, geometric symbols, units, and common CJK ideographs, then continues into radicals and CJK blocks. The requested range stops mid-unranged-list at `0x8431 -> 0x6630`; later pairs continue after this chunk.

## Dependencies

This data depends on surrounding declarations and generic iconv infrastructure outside the requested range:

- `__uint16_t` comes from included system/Newlib headers earlier in the file.
- `INVBLK` and `INVALC` come from the CCS table support headers, likely `ccsbi.h` or related included headers.
- Compile-time selectors `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` decide whether either table in this chunk is compiled.
- The file-level `_iconv_ccs_cns11643_plane1` descriptor after this chunk chooses the active table pointer and declares the table as `TABLE_SPEED_OPTIMIZED` or `TABLE_SIZE_OPTIMIZED`.
- Runtime lookup semantics are supplied by shared iconv CCS code, not by this generated table file.

## Risks And Edge Cases

The main risk is table-shape corruption. The generic lookup code likely trusts the metadata counts, array indexes, and block offsets; a single wrong word can misalign large parts of the conversion table while still compiling cleanly.

The speed table is sparse and relies on `INVBLK`/`INVALC` being interpreted differently. Confusing an absent high-byte block with an invalid low-byte slot would change fallback behavior for unmapped UCS values.

The size table has several internal invariants: range records must remain sorted and non-overlapping, range payload indexes must point to the correct payload starts, `0x0FCB` must match the first unranged record index, and the `0x0DA3` unranged count must match the full pair list beyond this chunk. These invariants are not enforced by the C compiler.

Because this is generated data, manual edits are risky. The file header says it was generated automatically, and the two table variants must stay semantically equivalent even though their layouts differ.

## Unresolved Cross-Chunk References

The requested range starts mid-`from_ucs_speed_cns11643_plane1[]`; the heading block, earlier blocks, array declaration, and opening conditional are in the previous chunk.

The requested range ends mid-`from_ucs_size_cns11643_plane1[]` unranged pair list. The remaining unranged mappings, the close of the size table, and the final `_iconv_ccs_cns11643_plane1` descriptor are in a later chunk.

The inverse CNS-to-UCS tables (`to_ucs_speed_cns11643_plane1[]` and `to_ucs_size_cns11643_plane1[]`) are outside this range. A whole-file report should compare those inverse tables with the UCS-to-CNS mappings here to identify duplicate Unicode mappings or one-way aliases.

The exact algorithms that consume speed and size tables are outside this file slice, so details such as binary-search strategy, error return behavior, and how `INVALC` propagates to iconv callers must be resolved from the shared CCS lookup implementation.
