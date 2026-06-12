# Chunk Research: chunk_9a3e75ba6d46_0003

Source path: `sources/linux/fs/nls/nls_cp949.c`  
Line range: 8203-12443

## Scope

This chunk is a data-table slice of the Linux NLS CP949/EUC-KR converter. It contains part of the Unicode-to-CP949 lookup table set used when converting Unicode code points to encoded bytes. There are no functions, macros, module declarations, or mutable variables in this line range.

The chunk starts inside `u2c_7A`, fully covers many `u2c_XX` tables, and ends inside `u2c_C6`.

## APIs and Data Definitions

Visible definitions are `static const unsigned char u2c_XX[512]` arrays. Each array maps one high Unicode byte page `0xXX` to CP949 byte pairs, with the low Unicode byte as the index.

Partially visible definitions:

- `u2c_7A`: begins before this chunk and closes at line 8261.
- `u2c_C6`: starts at line 12405 and continues beyond this chunk.

Fully visible definitions:

- `u2c_7B` through `u2c_9F`, covering Unicode high-byte pages `0x7B`-`0x9F`.
- `u2c_AC` through `u2c_C5`, covering Unicode high-byte pages `0xAC`-`0xC5`.

Each table has 512 bytes, arranged as 256 two-byte encoded output slots. A slot of `0x00, 0x00` represents an unmapped Unicode code point. Nonzero pairs are CP949/EUC-KR output bytes, for example many Hangul syllable pages in the `u2c_AC`-`u2c_C5` range contain dense pairs such as `0xB0, 0xA1` and subsequent CP949 extensions.

## Control Flow

No direct control flow exists in this chunk. The data participates in conversion flow defined later in the file:

1. `uni2char()` splits a Unicode value into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
2. It reads `page_uni2charset[ch]` to select a `u2c_XX` table.
3. It reads `uni2charset[cl * 2]` and `uni2charset[cl * 2 + 1]` to fill the output byte buffer.
4. If both bytes are zero, it reports `-EINVAL`; otherwise it returns two bytes written.

Therefore this chunk supplies table targets for the later dispatch array, but the actual indexing, bounds checks, and error handling are outside the chunk.

## State

All state in this chunk is immutable file-local static data:

- `static` limits symbol visibility to this translation unit.
- `const` places the mapping data in read-only storage.
- There is no runtime initialization, mutation, allocation, reference counting, or locking.

The only semantic state encoded by the arrays is whether each Unicode code point is mapped. That state is represented by either a nonzero two-byte CP949 sequence or the `0x00, 0x00` unmapped sentinel.

## Dependencies

Internal dependencies visible by context:

- The arrays depend on the naming convention expected by the later `page_uni2charset[256]` dispatch table.
- Their fixed length of 512 bytes depends on `uni2char()` using a low-byte index multiplied by two.
- The `0x00, 0x00` sentinel depends on `uni2char()` treating that exact pair as `-EINVAL`.

External/file-level dependencies not defined in this chunk:

- `wchar_t` input type and Linux errno values are used by later conversion functions.
- The NLS registration path and `struct nls_table` live after the table region.
- Reverse CP949-to-Unicode tables (`c2u_*` and `page_charset2uni`) live before this chunk and are not visible here.

## Risks

- Table corruption is high impact: a single byte error silently maps a Unicode code point to the wrong CP949 sequence or makes a valid character unmappable.
- The chunk boundary splits two arrays. Any chunk merge or review must preserve the leading part of `u2c_7A` and trailing part of `u2c_C6`; validating only this span cannot prove those arrays are complete.
- The fixed 512-byte layout is implicit. Adding or removing one byte would shift all following low-byte mappings while still looking like ordinary initializer data in local review.
- The sentinel `0x00, 0x00` is also a valid C initializer pattern, so missing mappings and accidental zeroing are visually hard to distinguish.
- This chunk has no local self-checks. Correctness depends on generated-table provenance or comparison against a known CP949 mapping source.

## Unresolved Cross-Chunk References

- The opening of `u2c_7A` is in the previous chunk; this chunk only contains its final initializer rows and closing brace.
- The remainder and closing brace of `u2c_C6` are in the next chunk.
- The later `page_uni2charset` table must include pointers to the arrays defined here for any page that should be searchable by `uni2char()`.
- The later `uni2char()` implementation defines the runtime meaning of these arrays, including buffer-length handling and invalid-code return values.
- Earlier chunks define the opposite-direction CP949-to-Unicode mapping tables; this chunk alone cannot confirm bidirectional consistency.
