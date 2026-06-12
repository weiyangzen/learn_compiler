# Chunk Research: chunk_b550e9d818c7_0001

Source: `sources/linux/fs/nls/nls_cp932.c`
Line range: 1-4153

## Scope

This chunk is the beginning of the Linux NLS implementation for Microsoft CP932 / Shift-JIS. It contains file metadata, kernel/NLS includes, generated CP932 lookup tables, the first-level CP932 high-byte dispatch table for byte-to-Unicode conversion, and the start of Unicode-to-CP932 reverse lookup pages. It does not contain the conversion functions, `struct nls_table`, or module init/exit code; those appear later in the same source file.

## APIs and Data Surfaces

- Includes kernel module and NLS dependencies: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`.
- Defines many `static const wchar_t c2u_XX[256]` tables for CP932 double-byte lead bytes. In this range the complete forward tables are:
  `c2u_81`, `c2u_82`, `c2u_83`, `c2u_84`, `c2u_87`, `c2u_88` through `c2u_9F`, `c2u_E0` through `c2u_EA`, `c2u_ED`, `c2u_EE`, and `c2u_FA` through `c2u_FC`.
- Defines `static const wchar_t *page_charset2uni[256]`, a 256-entry high-byte index. Valid CP932 lead bytes point to the matching `c2u_XX` table; unmapped lead bytes are `NULL`.
- Starts reverse mapping data:
  - `u2c_00hi[256 - 0xA0][2]` maps selected Unicode `U+00A0` through `U+00FF` characters to two-byte CP932 sequences.
  - `u2c_03`, `u2c_04`, `u2c_20`, `u2c_21`, `u2c_22`, `u2c_23`, `u2c_24`, `u2c_25`, `u2c_26`, `u2c_30`, `u2c_32`, `u2c_33`, and `u2c_4E` through the beginning of `u2c_6B` are Unicode high-byte pages, each laid out as 512 bytes so each low-byte slot stores a two-byte CP932 result.
- All symbols in this chunk are `static const`, so they are file-local read-only table data. The externally visible NLS API is not established in this chunk.

## Control Flow

There is no executable control flow in this line range. Behavior is table-driven and will be realized by later conversion routines.

The visible forward-mapping structure implies this flow for CP932 double-byte decoding:

1. Use the first byte as an index into `page_charset2uni`.
2. If the selected page pointer is `NULL`, the lead byte has no table in this generated mapping set.
3. Otherwise use the second byte as an index into the selected `c2u_XX[256]` table.
4. A `0x0000` entry represents an unmapped byte pair.

The reverse-mapping structure implies this flow for Unicode encoding:

1. Use the Unicode high byte to select a `u2c_XX` page in a later page index.
2. Use the Unicode low byte to address a pair of bytes in that 512-byte page.
3. A `{0x00, 0x00}` or `0x00, 0x00` pair represents no CP932 mapping for that Unicode code point.

## State and Invariants

- The forward tables are immutable generated data. Each table has 256 entries, so byte values can index directly without range normalization after the correct lead-byte page is chosen.
- `page_charset2uni` is sparse. CP932 lead-byte ranges covered here include `0x81-0x84`, `0x87-0x9F`, `0xE0-0xEA`, `0xED-0xEE`, and `0xFA-0xFC`; other indexes remain `NULL`.
- `0x0000` is used as the sentinel for invalid or unmapped CP932 byte pairs. This creates a convention that later code must treat table zero as "not found", not as a valid decoded NUL from a double-byte sequence.
- Reverse tables store two output bytes per Unicode low-byte slot. Their array size of 512 enforces `2 * 256` storage.
- This chunk ends in the middle of `u2c_6B`; the table is not complete within the requested line range.

## Dependencies

- Depends on kernel `wchar_t` and NLS definitions from the included Linux headers.
- Depends on the Linux NLS conversion contract outside this chunk, most likely the later `uni2char` and `char2uni` callbacks referenced by table naming and file role.
- The generated data depends semantically on Microsoft CP932 mapping data mentioned in the file header. The source URL in the header is historical context, not runtime behavior.

## Risks

- The tables are large and generated; hand edits are high risk because one wrong value silently changes filename/string transcoding behavior.
- Sparse `NULL` page entries require later callers to check page presence before indexing. Missing checks would cause null pointer dereferences.
- `0x0000` as an unmapped sentinel requires later code to distinguish invalid double-byte mappings from any single-byte NUL handling implemented elsewhere.
- CP932 has vendor extensions and compatibility mappings, visible in pages such as `0xFA-0xFC` and Unicode compatibility/private-style values such as `U+FAxx`. Round-trip behavior may be intentionally non-obvious and should be validated against the full generated mapping, not assumed from Unicode names alone.
- This chunk’s reverse tables are incomplete because the line range cuts off inside `u2c_6B`; any analysis of Unicode-to-CP932 coverage must be merged with later chunks.

## Unresolved Cross-Chunk References

- The actual `char2uni` decoding function is outside this chunk. It should confirm how single-byte ASCII/kana, bound-length handling, `page_charset2uni`, and `0x0000` sentinel failures are handled.
- The actual `uni2char` encoding function is outside this chunk. It should confirm how `u2c_00hi`, the reverse page tables, ASCII fast paths, unmapped returns, and output buffer length checks are handled.
- The reverse page index, likely mapping Unicode high bytes to `u2c_XX` arrays, starts after this chunk. It is needed to know which reverse tables in this chunk are reachable.
- Case-conversion tables and the exported `struct nls_table` are outside this range. They are needed to understand lower/upper callbacks and module registration behavior.
- `u2c_6B` continues beyond line 4153, so this chunk cannot independently verify the initializer is complete or correctly terminated.
