# Chunk Research: chunk_c6b591430647_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane14.c`
Line range: 10374-10763

## Scope

This chunk is the final slice of the generated CNS 11643 plane 14 CCS table source. Lines 10374-10722 close the `from_ucs_size_cns11643_plane14[]` data array for the size-optimized UCS-to-CNS11643-plane14 direction. Lines 10730-10760 define the exported built-in CCS descriptor `_iconv_ccs_cns11643_plane14`, and lines 10724 and 10762 close the surrounding conditional compilation regions.

The range is almost entirely generated constant data. It contains no functions and no direct runtime logic, but the descriptor is the public entry point that lets the iconv table backend discover this encoding when either `ICONV_FROM_UCS_CCS_CNS11643_PLANE14` or `ICONV_TO_UCS_CCS_CNS11643_PLANE14` is compiled in.

## APIs And Data Defined

- The visible tail of `from_ucs_size_cns11643_plane14[]` contains 348 unranged UCS-to-CCS mapping pairs, from `0x9659 -> 0x3434` at line 10374 through `0x9FA5 -> 0x6177` at line 10721.
- Every visible mapping line is commented with `Array index: 0x0658`, which is the table header's first-unranged-code index defined earlier in the same array. The comment is therefore a section marker for the unranged pair list, not a unique per-line index.
- The mapped UCS code points are high BMP CJK-related characters, including ranges around U+96xx through U+9Fxx. The encoded values are 16-bit CNS11643 plane 14 code values such as `0x3434`, `0x5D71`, `0x623F`, and `0x6177`.
- The chunk closes the size-optimized table under `#if defined (ICONV_FROM_UCS_CCS_CNS11643_PLANE14) && defined (TABLE_USE_SIZE_OPTIMIZATION)`.
- The exported descriptor `_iconv_ccs_cns11643_plane14` has type `const iconv_ccs_t` and initializes these fields in order: `TABLE_VERSION_1`, `ICONV_CCS_CNS11643_PLANE14`, `TABLE_16BIT`, the UCS-to-CCS optimization type and pointer, then the CCS-to-UCS optimization type and pointer.
- For UCS-to-CCS conversion, the descriptor selects `from_ucs_size_cns11643_plane14` with `TABLE_SIZE_OPTIMIZED` when size optimization is enabled, `from_ucs_speed_cns11643_plane14` with `TABLE_SPEED_OPTIMIZED` otherwise, or `NULL` when the from-UCS direction is not compiled.
- For CCS-to-UCS conversion, the descriptor similarly selects `to_ucs_size_cns11643_plane14`, `to_ucs_speed_cns11643_plane14`, or `NULL` depending on `ICONV_TO_UCS_CCS_CNS11643_PLANE14` and `TABLE_USE_SIZE_OPTIMIZATION`.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is indirect:

1. `ccsbi.c` conditionally adds `&_iconv_ccs_cns11643_plane14` to the global built-in CCS list when either plane 14 direction macro is enabled.
2. The table CES code looks up an encoding by comparing requested names against `_iconv_ccs[i]->name`.
3. For UCS-to-CCS conversion, the table backend reads the descriptor's `from_ucs_type` and `from_ucs` pointer; size-optimized tables are searched through the generic size-table lookup path.
4. For CCS-to-UCS conversion, the backend reads `to_ucs_type` and `to_ucs` and chooses the size or speed lookup path accordingly.
5. For 16-bit conversions, the backend emits or consumes two bytes per character after lookup succeeds.

The preprocessor branches in the descriptor are the only chunk-local selection mechanism. They are compile-time choices, not runtime branches.

## State And Data Effects

- The chunk defines immutable static table data and one immutable exported descriptor. It does not mutate state, allocate memory, perform I/O, or call other code.
- The descriptor controls which table pointer the iconv backend stores in its per-conversion CCS descriptor during initialization.
- A successful lookup using visible `from_ucs_size_cns11643_plane14[]` entries maps BMP Unicode scalar values in the visible U+9659-U+9FA5 span to CNS11643 plane 14 16-bit codes.
- If a visible mapping pair is wrong, the symptom appears later as incorrect encoded output for that Unicode character, or as a false invalid-character result if table ordering/format invariants are broken.
- If a descriptor branch selects `NULL` because a direction macro is absent, that conversion direction is intentionally unavailable through this built-in table.

## Dependencies

- The file includes `ccsbi.h`, `<_ansi.h>`, `<sys/types.h>`, `<sys/param.h>`, `ccs.h`, and `ccsnames.h` earlier in the file. This chunk depends on their definitions for `iconv_ccs_t`, `__uint16_t`, `TABLE_VERSION_1`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and `ICONV_CCS_CNS11643_PLANE14`.
- The descriptor depends on table symbols defined in earlier chunks of this same file: `to_ucs_speed_cns11643_plane14[]`, `to_ucs_size_cns11643_plane14[]`, `from_ucs_speed_cns11643_plane14[]`, and `from_ucs_size_cns11643_plane14[]`.
- The visible unranged pairs depend on the size-optimized table header and range list defined before this chunk, including the counts and `First unranged code index` value.
- Consumers depend on `ccsbi.c` for registration in `_iconv_ccs[]` and on `newlib/libc/iconv/ces/table.c` for the generic lookup and byte emission/consumption paths.
- The conditional compilation contract depends on build macros `ICONV_FROM_UCS_CCS_CNS11643_PLANE14`, `ICONV_TO_UCS_CCS_CNS11643_PLANE14`, and `TABLE_USE_SIZE_OPTIMIZATION`.

## Risks And Invariants

- This is generated data; manual edits risk corrupting an encoding table that has no local semantic checks.
- The size-optimized table format is positional. The earlier header says there are range records followed by an unranged pair list; changing, deleting, or inserting a visible pair without updating the earlier counts would desynchronize lookup.
- The visible unranged entries appear sorted by UCS code point. Size-table lookup code may rely on sorted data for efficient or correct search; preserving order is an important invariant.
- The descriptor casts array addresses to `(__uint16_t *)`, discarding `const` at the cast site even though the descriptor field is `const __uint16_t *`. This matches the generated pattern but would be risky if reused in a mutable API.
- The two comments on `to_ucs_size_cns11643_plane14` and `to_ucs_speed_cns11643_plane14` both say "speed-optimized table"; the first is misleading because the branch marks it `TABLE_SIZE_OPTIMIZED`. The initializer value is authoritative.
- If only one conversion direction is compiled, the descriptor still exists but one table pointer is `NULL`. Initialization code must avoid selecting an unavailable direction.
- The outer file is guarded by `#if defined (ICONV_TO_UCS_CCS_CNS11643_PLANE14) || defined (ICONV_FROM_UCS_CCS_CNS11643_PLANE14)`. A mismatch between `ccsbi.c` registration macros and this file's macros would create either missing symbols or unreachable tables.

## Unresolved Cross-Chunk References

- The beginning of `from_ucs_size_cns11643_plane14[]` is outside this chunk, so the exact range-count, unranged-count, and prior mapping entries must be verified there.
- The speed-optimized UCS-to-CCS table and both CCS-to-UCS tables are referenced by the descriptor but defined in earlier line ranges.
- The `ICONV_CCS_CNS11643_PLANE14` string/name value comes from `ccsnames.h`, not this chunk.
- The exact algorithms and assumptions of `find_code_size()` and `find_code_speed()` are outside this chunk; this report infers lookup behavior from the table backend's use of the optimization flags.
- The source generator and authoritative CNS11643 mapping data are not visible here, so mapping correctness can only be checked structurally within this chunk.
