# Chunk Research: chunk_b3d02b03a426_0001

Source path: `sources/linux/fs/nls/nls_cp950.c`
Line range: 1-4047

## Scope

This chunk is the opening slice of the Linux NLS CP950/Big5 conversion table source. It contains the file banner, Linux/NLS includes, all visible charset-to-Unicode page tables for CP950 lead bytes, the `page_charset2uni` dispatch table, and the beginning of Unicode-to-charset reverse tables.

The range is data-only after the includes. It defines no functions, module registration routines, structs, or executable statements. The chunk ends inside the `u2c_53[512]` initializer at the row for Unicode low-byte range `0xF0-0xF3`; the rest of `u2c_53`, later reverse tables, case-conversion arrays, conversion functions, and module boilerplate are outside this chunk.

## APIs And Data Defined

- Includes: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`. These support the later `nls_table` registration and conversion callbacks outside this chunk.
- `static const wchar_t c2u_XX[256]` tables define CP950 double-byte lead-page mappings from trailing byte to Unicode code point. This chunk defines 87 such tables:
  - Continuous pages `c2u_A1` through `c2u_C6`.
  - No `c2u_C7` or `c2u_C8`; those pages are represented as `NULL` in `page_charset2uni`.
  - Continuous pages `c2u_C9` through `c2u_F9`.
- `static const wchar_t *page_charset2uni[256]` maps the first CP950 byte to one of the `c2u_*` tables. Entries below `0xA1` are `NULL`; entries `0xA1-0xC6`, `0xC9-0xF9` point at the corresponding page tables; entries `0xC7`, `0xC8`, and `0xFA-0xFF` are `NULL`.
- `static const unsigned char u2c_XX[512]` tables begin the reverse Unicode-to-CP950 mapping. This chunk starts 18 reverse tables: `u2c_02`, `u2c_03`, `u2c_20`, `u2c_21`, `u2c_22`, `u2c_23`, `u2c_25`, `u2c_26`, `u2c_30`, `u2c_31`, `u2c_32`, `u2c_33`, `u2c_4E`, `u2c_4F`, `u2c_50`, `u2c_51`, `u2c_52`, and partial `u2c_53`.
- Each `u2c_*[512]` table stores two bytes per Unicode low-byte index: offset `cl * 2` is the CP950 first byte and `cl * 2 + 1` is the second byte. `0x00, 0x00` means unmapped.
- `0x0000` entries in `c2u_*` tables are unmapped byte positions. The generated tables also include compatibility mappings for punctuation, symbols, Greek letters, Bopomofo, box drawing, Euro, CJK ideographs, and CP950 vendor/private extensions.

## Control Flow

There is no direct runtime control flow in this chunk. The visible tables are consumed by conversion functions later in the same file:

1. The later `char2uni()` callback treats single-byte ASCII separately, then uses the first byte of a double-byte sequence as an index into `page_charset2uni`.
2. If the page pointer is non-`NULL`, the second byte indexes the selected `c2u_*` table and returns the Unicode `wchar_t` value when the entry is nonzero.
3. Missing pages, zero table entries, and incomplete byte sequences are handled by the later conversion code with NLS error returns.
4. The later `uni2char()` callback uses `page_uni2charset` and the `u2c_*` tables. The reverse dispatch table itself is outside this chunk, but it will point to the reverse tables that begin here.

The dispatch shape means this chunk controls most successful CP950 double-byte decoding and the early portion of Unicode encoding, but the actual branching and error handling live after this requested range.

## State And Data Effects

- All objects in this chunk are `static const`; they have internal linkage and immutable storage.
- The chunk performs no allocation, locking, I/O, mutation, registration, or reference counting.
- Runtime state affected by consumers is limited to conversion output: callers receive Unicode code points from `c2u_*` tables or CP950 byte pairs from `u2c_*` tables.
- The `page_charset2uni` array is the key state-free index structure for decoding. Its `NULL` entries intentionally reject unsupported lead bytes without needing separate range tests for every gap.
- Table order and dimensions are semantic: `c2u_*[256]` must be indexable by an unsigned trailing byte, and `u2c_*[512]` must preserve two-byte slots for all 256 low-byte values.

## Dependencies

- Depends on Linux kernel type and NLS declarations, especially `wchar_t`, `struct nls_table`, callback signatures, and module registration helpers from the included headers.
- The source is generated from Microsoft CP950/Unicode mapping data, according to the file banner; the generator/source mapping is not present in this chunk.
- Later code in this same file depends on these exact symbol names:
  - `char2uni()` consumes `page_charset2uni` and therefore all referenced `c2u_*` tables.
  - `page_uni2charset` consumes the `u2c_*` tables; its definition starts after this chunk.
  - `uni2char()` consumes `page_uni2charset` and the reverse tables.
  - `struct nls_table table` later binds the conversion callbacks and case tables for module registration.
- External filesystem/NLS users do not reference these static tables directly; they access them through the registered NLS table for CP950/Big5.

## Risks And Invariants

- Generated table fidelity is the main invariant. Any changed code point, byte pair, zero sentinel, or dispatch pointer can silently change filename or text conversion behavior.
- `0x0000` and `0x00, 0x00` are sentinel values, not valid mappings. Accidentally replacing a sentinel with data can accept invalid byte sequences; accidentally replacing data with a sentinel can make valid characters fail conversion.
- Lead-page coverage must match `page_charset2uni`. Adding a `c2u_*` table without wiring it into the dispatch array, or wiring a `NULL`/wrong page pointer, breaks decoding for that lead byte.
- The absent `c2u_C7` and `c2u_C8` tables appear intentional because the dispatch table leaves pages `0xC7` and `0xC8` as `NULL`. A table-completeness checker must not assume every page from `A1` to `F9` exists.
- Reverse tables are dense 512-byte arrays. Off-by-one edits corrupt pairs for subsequent Unicode low bytes because each logical slot spans two initializer bytes.
- The requested range is not a syntactically complete C translation unit: it stops in the middle of `u2c_53`. Chunk-local parsers or compilers must account for the cross-chunk initializer continuation.
- Multiple Unicode values may map to compatibility or vendor CP950 byte pairs, and some mappings may not be round-trip symmetric with the forward tables. Round-trip assumptions need validation against the full generated table.

## Unresolved Cross-Chunk References

- `u2c_53` is incomplete at line 4047; lines after this chunk finish that table before `u2c_54` begins.
- Reverse tables after `u2c_53`, including the rest of Unicode pages used by CP950, are outside this chunk.
- `page_uni2charset[256]`, which wires Unicode high bytes to the `u2c_*` tables, is outside this chunk, so the full encoding coverage cannot be verified here.
- `charset2lower[256]` and `charset2upper[256]` are outside this chunk; case-conversion behavior cannot be assessed from this range.
- `uni2char()`, `char2uni()`, the `nls_table` instance, `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(big5)` are all later in the file.
- Full CP950 behavior depends on later error-handling logic and module registration; this chunk supplies lookup data but not the public callback implementation.
