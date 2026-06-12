# Chunk Research: chunk_2253e8d7e667_0002

Source path: `sources/linux/fs/nls/nls_cp950.c`
Line range: 4048-8287

## Scope

This chunk is a static data-table segment of the Linux NLS CP950/Big5 converter. It starts in the final rows of `u2c_53`, contains complete Unicode-to-charset tables `u2c_54` through `u2c_92`, and ends on the declaration line for `u2c_93`.

The tables are generated lookup data, not executable logic. Each `u2c_XX` array is declared as:

```c
static const unsigned char u2c_XX[512]
```

Each array covers one Unicode high-byte page `0xXX`. The low byte of the Unicode code point indexes a two-byte output slot: offset `low * 2` stores the CP950 lead byte, and offset `low * 2 + 1` stores the CP950 trail byte. A pair of `0x00, 0x00` marks an unmapped Unicode code point.

## APIs And Data Defined

No callable APIs are defined in this chunk.

Static data visible in this chunk:

- Tail of `u2c_53`: lines 4048-4051 are the last entries and closing brace for the Unicode `0x53xx` mapping table defined before this chunk.
- Complete tables `u2c_54` through `u2c_92`: lines 4053-8285 define mappings for Unicode pages `0x54xx` through `0x92xx`.
- Start of `u2c_93`: line 8287 declares the next table, but its entries are outside this chunk.

Representative mapping pattern:

- Nonzero pairs such as `0xA6, 0x53` encode a CP950 two-byte character.
- `0x00, 0x00` entries represent invalid or unsupported reverse mappings.
- Comments such as `/* 0x00-0x03 */` describe the covered low-byte positions for groups of four Unicode code points.

## Control Flow

There is no local control flow in this range. Runtime control flow is supplied later by `uni2char()`:

1. Split the input Unicode value into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
2. Load the page table with `page_uni2charset[ch]`.
3. For the tables in this chunk, `page_uni2charset[0x54]` through `page_uni2charset[0x92]` point at `u2c_54` through `u2c_92`.
4. Read two bytes from `table[cl * 2]` and `table[cl * 2 + 1]`.
5. Return `-EINVAL` if both bytes are zero; otherwise emit the two-byte CP950 sequence.

The chunk therefore supplies data for the reverse conversion path only: Unicode to CP950 bytes.

## State

All data in this chunk is `static const`, so it is immutable after compilation and private to this translation unit.

There is no dynamic allocation, mutable global state, locking, reference counting, or per-call state in the chunk. The only stateful effect is binary size and read-only memory footprint from the many 512-byte tables.

## Dependencies

Internal dependencies visible across chunks:

- `page_uni2charset` later in the file indexes these `u2c_XX` tables by Unicode high byte. The complete tables in this chunk are consumed by entries for `0x54` through `0x92`.
- `uni2char()` later in the file depends on every `u2c_XX` table having exactly 512 bytes, because it uses `cl * 2` addressing without per-table length metadata.
- The tail of `u2c_53` depends on the declaration and earlier entries from the previous chunk.
- The `u2c_93` table declaration at line 8287 depends on entries and closing syntax in the next chunk.

External dependencies:

- Kernel NLS registration and conversion callbacks are outside this chunk, but the data ultimately backs the `struct nls_table` for charset `"cp950"` / alias `"big5"`.
- The source comment states the mapping data was automatically generated from Microsoft Unicode code-page data; this chunk relies on that generated table as the authority for mapping correctness.

## Risks

- Boundary-sensitive tables: this chunk starts and ends inside table definitions. Reviewing or regenerating only this range can miss syntax and mapping continuity issues in `u2c_53` and `u2c_93`.
- Positional correctness is critical. A single inserted, removed, or shifted byte would corrupt all following low-byte mappings in that table while still compiling if the initializer size remains accepted.
- `0x00, 0x00` is an invalid sentinel in the later `uni2char()` logic. Any real mapping that should encode to two zero bytes cannot be represented, though CP950 two-byte mappings do not use that byte pair.
- Tables are private and generated, so semantic validation requires cross-checking against the authoritative CP950 mapping source or round-trip tests with the corresponding `c2u_*` tables.
- Because `uni2char()` treats any non-NULL page table as a two-byte mapping page, accidental addition of a page pointer for a malformed table would cause two-byte output for that Unicode high byte.

## Unresolved Cross-Chunk References

- `u2c_53` declaration and most entries are before line 4048.
- `u2c_93` entries and closing brace are after line 8287.
- `page_uni2charset` is outside this chunk and confirms which `u2c_*` arrays are reachable.
- `uni2char()` is outside this chunk and defines the exact lookup, error, and output behavior for these arrays.
- The forward `char2uni()` path and `c2u_*` tables are outside this chunk; consistency between forward and reverse mappings is not verifiable from this slice alone.
