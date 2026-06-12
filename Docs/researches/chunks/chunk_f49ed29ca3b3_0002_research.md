# Chunk Research: chunk_f49ed29ca3b3_0002

Source: `sources/linux/fs/nls/nls_cp949.c`  
Line range: 3983-8202

## Scope

This chunk is a generated data-table section of the Linux NLS `cp949` charset implementation. It contains no executable functions, but it defines static lookup tables that are later consumed by the file's `char2uni()` and `uni2char()` conversion callbacks.

The chunk begins in the middle of `c2u_F1[256]` and ends in the middle of `u2c_7A[512]`, so both boundaries depend on adjacent chunks for complete table definitions.

## APIs and Data Surfaces

- `c2u_F1[256]` tail, lines 3983-4002: completes the CP949 lead-byte `0xF1` charset-to-Unicode page. The declaration starts before this chunk at line 3968.
- `c2u_F2[256]` through `c2u_FD[256]`, lines 4004-4434: complete charset-to-Unicode pages for CP949 lead bytes `0xF2` through `0xFD`.
- `page_charset2uni[256]`, lines 4436-4469: dispatch table indexed by the first CP949 byte. Most low indexes are `NULL`; valid double-byte pages include `0x81` through `0xFD`, with visible gaps such as `0xC9`, `0xFE`, and `0xFF`.
- `u2c_01[512]` through `u2c_79[512]`, lines 4471-8193: Unicode-to-CP949 reverse pages for Unicode high bytes `0x01`, `0x02`, `0x03`, `0x04`, `0x11`, `0x20`-`0x26`, `0x30`-`0x33`, and `0x4E`-`0x79`.
- `u2c_7A[512]` head, lines 8195-8202: starts the Unicode high-byte `0x7A` reverse page. The table continues after this chunk.

The `c2u_*` arrays store `wchar_t` Unicode scalar values by low-byte index. `0x0000` entries represent unmapped or invalid byte positions, not the NUL character in normal double-byte decoding.

The `u2c_*` arrays store two bytes per Unicode low-byte index, hence 512 bytes per page. For Unicode `uni`, callers use `cl = uni & 0xFF`; the encoded CP949 result is at `table[cl * 2]` and `table[cl * 2 + 1]`. A pair of `0x00, 0x00` marks an unmapped Unicode code point.

## Control Flow

There is no local branching or function-level control flow in this chunk. Runtime control flow is table-driven:

- In later `char2uni()`, the first CP949 byte selects `page_charset2uni[ch]`; if that pointer is non-`NULL` and the second byte is nonzero, the second byte indexes the selected `c2u_*` page.
- In later `uni2char()`, the Unicode high byte selects `page_uni2charset[ch]`; that dispatch table is outside this chunk but references many `u2c_*` arrays defined here.
- Invalid forward entries are detected when a `c2u_*` lookup returns `0x0000`.
- Invalid reverse entries are detected when a `u2c_*` lookup yields the two-byte pair `0x00, 0x00`.

The chunk's only dispatch structure, `page_charset2uni`, is therefore the visible bridge from byte-oriented CP949 input to the generated `c2u_*` data pages.

## State

All state in this chunk is file-local, `static const`, and read-only:

- `c2u_*` tables are immutable forward mappings.
- `page_charset2uni` is an immutable pointer table.
- `u2c_*` tables are immutable reverse mappings.

There is no mutable global state, allocation, locking, reference counting, or per-call cache in this chunk. The conversion state is entirely implicit in caller-provided input bytes and the selected table index.

## Dependencies

Visible type dependencies:

- `wchar_t` for Unicode entries in `c2u_*` tables.
- `unsigned char` for encoded CP949 byte pairs in `u2c_*` tables.

Cross-table dependencies:

- `page_charset2uni` references `c2u_81` through `c2u_FD`. Many referenced `c2u_*` pages are defined before this chunk; `c2u_F2` through `c2u_FD` are defined in this chunk; `c2u_F1` is split across the previous chunk and this one.
- `u2c_*` tables defined here are later referenced by `page_uni2charset`, which is outside this chunk.
- The conversion routines, NLS registration structure, and module init/exit code are outside this chunk.

## Risks

- Boundary split risk: this chunk starts inside `c2u_F1` and ends inside `u2c_7A`. Any automated extraction or regeneration must preserve the missing prefix/suffix from adjacent chunks.
- Generated-table correctness risk: the file comment says the tables were automatically generated from a Microsoft mapping source. Manual edits to individual values can silently create asymmetric mappings between `c2u_*` and `u2c_*`.
- Sentinel ambiguity risk: `0x0000` in `c2u_*` and `0x00, 0x00` in `u2c_*` are treated as invalid mappings by later code. A real mapping to U+0000 is therefore not representable through these double-byte table paths.
- Sparse-page risk: `page_charset2uni` intentionally contains `NULL` pages and invalid holes. Later `char2uni()` falls back to treating an unrecognized first byte as a one-byte character, so an incorrect `NULL` entry changes error behavior into single-byte decoding.
- Index-shape risk: `u2c_*` tables require exactly two bytes per low-byte value. Any missing or extra initializer shifts all later mappings in that page.

## Unresolved Cross-Chunk References

- The declaration and first half of `c2u_F1[256]` are above line 3983.
- The `c2u_81` through `c2u_F0` tables referenced by `page_charset2uni` are mostly outside this chunk.
- `u2c_7A[512]` continues after line 8202, and `u2c_7B` and later reverse pages are outside this chunk.
- `page_uni2charset[256]`, which binds the `u2c_*` pages to `uni2char()`, is below this chunk.
- `char2uni()`, `uni2char()`, `charset2lower`, `charset2upper`, and the `struct nls_table` registration are below this chunk.
