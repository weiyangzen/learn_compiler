# Chunk Research: chunk_d12ba4e7f346_0002

Source: `sources/linux/fs/nls/nls_cp936.c`
Line range: 3986-8214

## Scope

This chunk covers the transition from the tail of the CP936 byte-to-Unicode table area into the Unicode-to-CP936 table area. It starts in the middle of `c2u_F1`, includes complete `c2u_F2` through `c2u_FE`, includes the `page_charset2uni` dispatch table, and then includes `u2c_00` through most of `u2c_7A`. It ends before `u2c_7A` closes and before `u2c_7B` begins.

The code in this range is generated static lookup data. There are no executable functions, loops, branches, allocations, locks, or error paths in this chunk itself.

## APIs And Data Structures

The externally relevant API surface is indirect: later conversion callbacks index the arrays defined here.

- `static const wchar_t c2u_F1[256]` through `c2u_FE[256]`: byte-to-Unicode pages for CP936 lead bytes `0xF1` through `0xFE`. The chunk begins after the declaration of `c2u_F1`, so only the latter part of that table is visible here.
- `static const wchar_t *page_charset2uni[256]`: page dispatch table keyed by the first input byte. Entries `0x81` through `0xFE` point at `c2u_81` through `c2u_FE`; most lower entries are `NULL`; index `0xFF` is `NULL`.
- `static const unsigned char u2c_00[512]` through `u2c_7A[512]`: Unicode high-byte pages for reverse mapping from Unicode to CP936. Each Unicode low byte indexes two adjacent bytes, so `u2c_NN[cl * 2]` and `u2c_NN[cl * 2 + 1]` form a CP936 output pair. The chunk ends inside `u2c_7A`.

Visible table conventions:

- `0x0000` in `c2u_*` tables marks unmapped CP936 byte pairs.
- `0x00, 0x00` in `u2c_*` tables marks unmapped Unicode code points.
- `u2c_00` intentionally contains many zero pairs; later code treats zero pairs specially and falls back to single-byte ASCII for `U+0000` through `U+007F`.
- Comments such as `/* 0x40-0x47 */` document the low-byte or low-codepoint offsets within each page.

## Control Flow

No control flow is defined in this chunk. The lookup flow, as implied by the visible tables and by later code in the same file, is:

- CP936 to Unicode: `char2uni()` reads the first byte as `ch`, fetches `page_charset2uni[ch]`, and if that page pointer is non-`NULL`, indexes the second byte `cl` into the selected `c2u_*` table. A resulting `0x0000` means invalid mapping.
- Unicode to CP936: `uni2char()` splits a `wchar_t` into high byte `ch` and low byte `cl`, fetches `page_uni2charset[ch]`, and indexes a two-byte pair at `cl * 2`. For `ch == 0`, it uses `u2c_00` directly and falls back to single-byte ASCII if the pair is zero and `cl < 0x80`.
- The `u2c_*` tables in this chunk are consumed through `page_uni2charset`, which is outside this line range.

## State

All state in this chunk is immutable file-local data:

- `static const` arrays live in the module image and are shared read-only by all callers.
- There is no mutable global state, per-call state, cache, or lifetime management in this range.
- The dispatch table stores pointers to other static tables in the same translation unit; no ownership transfer is involved.

## Dependencies

Compile-time dependencies visible or implied from this chunk:

- `wchar_t` must be available from the Linux headers included earlier in the file.
- `NULL` is used by `page_charset2uni`.
- The `c2u_*` tables referenced by `page_charset2uni` include tables defined before this chunk (`c2u_81` through `c2u_F0`) and tables visible in this chunk (`c2u_F1` through `c2u_FE`).
- The reverse tables in this chunk are later referenced by `page_uni2charset`, which is defined after the chunk.

Runtime dependencies:

- Later conversion functions rely on the exact array dimensions: 256 `wchar_t` entries for `c2u_*` pages and 512 bytes for `u2c_*` pages.
- Indexing assumes an unsigned 8-bit page key and low-byte offset. The table sizes match that assumption.

## Risks And Edge Cases

- Table integrity is the main risk. A single wrong constant changes charset conversion behavior without compiler diagnostics.
- `page_charset2uni` must stay aligned with byte values. Any insertion, deletion, or misordered pointer would redirect a CP936 lead byte to the wrong page.
- The chunk begins and ends mid-table region. Reviewing only this chunk cannot prove that `c2u_F1` opens correctly or that `u2c_7A` closes with exactly 512 bytes.
- Zero is both a sentinel and a valid Unicode scalar in other contexts. Later `uni2char()` explicitly treats `U+0000` as legal through the ASCII fallback; this depends on the special logic outside this chunk, not the table alone.
- `char2uni()` later checks `charset2uni && cl`, so a double-byte sequence with low byte `0x00` never indexes these pages even if a table entry exists.
- The table comments document offsets but are not machine-checked here. They can drift from values if generated data is edited manually.

## Unresolved Cross-Chunk References

- `c2u_F1` starts before line 3986; its declaration and early entries are outside this chunk.
- `c2u_81` through `c2u_F0` are referenced by `page_charset2uni` but defined before this chunk.
- `u2c_7A` continues after line 8214; its closing entries and initializer terminator are outside this chunk.
- `u2c_7B` and later reverse pages are outside this chunk but are adjacent continuation data for the same reverse mapping system.
- `page_uni2charset`, `charset2lower`, `charset2upper`, `uni2char()`, `char2uni()`, and NLS registration are defined after this chunk and provide the executable behavior that consumes these tables.
