# Chunk Research: chunk_43d5c5a9b130_0003

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`
Line range: 10123-11211

## Scope

This chunk covers the tail of the generated CNS 11643 plane 1 built-in CCS table source. Lines 10123-11170 are data entries and closure for the size-optimized UCS-to-CNS11643-plane1 table. Lines 11174-11208 define the exported built-in CCS descriptor `_iconv_ccs_cns11643_plane1`. Line 11210 closes the outer compile guard for this generated file.

## APIs and Exports

- Exports `const iconv_ccs_t _iconv_ccs_cns11643_plane1` at lines 11178-11208 when either `ICONV_TO_UCS_CCS_CNS11643_PLANE1` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` enabled the file body.
- The descriptor uses the `iconv_ccs_t` structure declared in `ccs.h`, with fields for table version, CCS name, bit width, UCS-to-CCS optimization type/table pointer, and CCS-to-UCS optimization type/table pointer.
- The descriptor declares:
  - `TABLE_VERSION_1` at line 11181.
  - `ICONV_CCS_CNS11643_PLANE1` at line 11182.
  - `TABLE_16BIT` at line 11183.
- The descriptor conditionally points `from_ucs` to either `from_ucs_size_cns11643_plane1`, `from_ucs_speed_cns11643_plane1`, or `NULL` depending on `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` at lines 11184-11195.
- It conditionally points `to_ucs` to either `to_ucs_size_cns11643_plane1`, `to_ucs_speed_cns11643_plane1`, or `NULL` depending on `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` at lines 11196-11207.

## Data Layout

- Lines 10123-11169 are pairs of 16-bit literals in the `from_ucs_size_cns11643_plane1[]` initializer that began before this chunk.
- Earlier visible context shows this size-optimized table begins at lines 6370-6375 with:
  - ranges count `0x017D`
  - unranged code count `0x0DA3`
  - first unranged pair index `0x0FCB`
- In this chunk, every mapping comment says `Array index: 0x0FCB`; this is the unranged mapping section, where each logical record is a pair:
  - first value: UCS code point, e.g. `0x83CC`, `0xFFE0`
  - second value: CNS11643 plane 1 code, e.g. `0x6165`, `0x2266`
- The visible mappings run from CJK and symbol-adjacent Unicode values beginning at `0x83CC` on line 10123 through fullwidth currency symbols `0xFFE0`, `0xFFE1`, and `0xFFE5` on lines 11167-11169.
- The table terminates with `};` at line 11170 and is compiled only inside `ICONV_FROM_UCS_CCS_CNS11643_PLANE1 && TABLE_USE_SIZE_OPTIMIZATION`, closed at line 11172.

## Control Flow

- There is no runtime branching or executable function body in this chunk.
- Compile-time control flow selects table availability and descriptor pointer fields:
  - If `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION` are set, the descriptor advertises `TABLE_SIZE_OPTIMIZED` and points to `from_ucs_size_cns11643_plane1`.
  - If `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is set without `TABLE_USE_SIZE_OPTIMIZATION`, it advertises `TABLE_SPEED_OPTIMIZED` and points to `from_ucs_speed_cns11643_plane1`.
  - If UCS-to-CNS conversion is not built, it still records `TABLE_SPEED_OPTIMIZED` but stores a `NULL` `from_ucs` pointer.
  - The same pattern is repeated for CNS-to-UCS selection using `ICONV_TO_UCS_CCS_CNS11643_PLANE1`.
- Runtime consumers in the table CES code choose lookup helpers from the descriptor optimization field: size-optimized tables are passed to `find_code_size`, while speed-optimized tables are passed to `find_code_speed`.

## State and Mutability

- All state in this chunk is static or const data. The mapping array is `static const __uint16_t` in its declaration before the chunk, and `_iconv_ccs_cns11643_plane1` is a global const descriptor.
- The chunk introduces no mutable globals, heap allocation, file IO, or side effects.
- The descriptor stores pointers cast to `(__uint16_t *)`, dropping const at the cast site even though the underlying arrays are declared const. Consumers should treat these tables as read-only.

## Dependencies

- Depends on macros and typedefs from included headers visible near the top of the file: `ccsbi.h`, `_ansi.h`, `sys/types.h`, `sys/param.h`, `ccs.h`, and `ccsnames.h`.
- Depends on generated arrays declared in other chunks of the same file:
  - `to_ucs_speed_cns11643_plane1`
  - `to_ucs_size_cns11643_plane1`
  - `from_ucs_speed_cns11643_plane1`
  - `from_ucs_size_cns11643_plane1`
- Depends on build feature macros:
  - `ICONV_TO_UCS_CCS_CNS11643_PLANE1`
  - `ICONV_FROM_UCS_CCS_CNS11643_PLANE1`
  - `TABLE_USE_SIZE_OPTIMIZATION`
- The exported descriptor is expected to be referenced from the built-in CCS registry declared in `ccsbi.h` and used by iconv CES table conversion code.

## Risks and Edge Cases

- Generated-data integrity is the main risk. Any incorrect literal pair in lines 10123-11169 silently changes conversion results for affected UCS code points.
- The size-optimized table header, range section, and first-unranged index live outside this chunk. This chunk assumes the repeated `0x0FCB` comments match the actual `FIRST_UNRANGED_INDEX_INDEX` metadata and that the total unranged pair count remains consistent.
- Because the descriptor can expose a `NULL` table pointer when a conversion direction is disabled, callers must honor build-time direction support and avoid using absent tables.
- The descriptor fallback optimization type for missing directions is `TABLE_SPEED_OPTIMIZED` even with a `NULL` pointer. This appears to match nearby generated CCS files, but it means the pointer is the authoritative absence signal.
- The comments on lines 11199 and 11203 both say "speed-optimized table" for CNS-to-UCS, even line 11199 selects `to_ucs_size_cns11643_plane1`; this is a documentation/comment inconsistency, not a functional difference.
- The cast from `const __uint16_t *` table storage to `__uint16_t *` may be tolerated by the existing `iconv_ccs_t` field type but weakens compile-time const protection.

## Unresolved Cross-Chunk References

- The start of `from_ucs_size_cns11643_plane1[]`, including metadata and the range list, is before this chunk and must be validated with prior chunks for full table consistency.
- The speed-optimized UCS-to-CNS table and both CNS-to-UCS tables are outside this chunk; this chunk only selects them by symbol name in the descriptor.
- The outer file guard opened before this range controls whether `_iconv_ccs_cns11643_plane1` is emitted at all; only its closing `#endif` is visible here.
- Lookup semantics for the size-optimized pair stream depend on `find_code_size` in the CES table implementation, outside this source file.
