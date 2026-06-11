## `sources/bpf-next/fs/nls/nls_cp949.c`

**Purpose:** This chunk is almost entirely CP949/NLS conversion data. It defines static lookup tables for converting CP949 byte sequences to Unicode code points and Unicode pages back to CP949 byte pairs.

**Important symbols/configuration:** Visible forward tables include `c2u_F2` through `c2u_FD`, plus the tail of a preceding `c2u_*` table. Each is a `static const wchar_t[256]`, indexed by CP949 trail byte. `0x0000` marks unmapped entries. `page_charset2uni[256]` maps lead bytes to the corresponding `c2u_*` page tables; many entries are `NULL`, with populated ranges mainly `0x81` through `0xFD` and explicit holes such as `0xC9`, `0xFE`, and `0xFF`.

Reverse tables are `static const unsigned char u2c_XX[512]`, where `XX` appears to be the high byte of a Unicode code point page. Each Unicode low-byte slot stores two bytes of CP949 output. Visible pages include symbol/Hangul/Hanja-related ranges such as `u2c_01`, `u2c_02`, `u2c_03`, `u2c_04`, `u2c_11`, `u2c_20` through `u2c_26`, `u2c_30` through `u2c_33`, and CJK pages `u2c_4E` through partial `u2c_7A`.

**Dependencies:** The chunk depends on C kernel types such as `wchar_t` and ordinary static storage. It references many `c2u_*` symbols not fully visible here, so this chunk is only part of the full mapping module.

**Integration role:** These tables are likely consumed by conversion routines elsewhere in the same file: CP949 decode can select `page_charset2uni[first_byte]` then index by second byte, while encode can select a `u2c_XX` table by Unicode high byte and read a two-byte CP949 result. The data lives in read-only storage and directly determines filesystem charset behavior for CP949 names.

**Risks:** Correctness depends on exact table shape: `c2u_*` arrays must remain 256 entries, `u2c_*` arrays must remain 512 bytes, and `page_charset2uni` must align lead-byte indexes with the matching page tables. `0x0000` and `0x00,0x00` are both unmapped sentinels, so accidental valid mappings to zero would be ambiguous. Some reverse mappings may intentionally choose one CP949 representation among aliases; changing entries can break round-trip behavior or compatibility with existing filenames. The file is large generated-style data, so manual edits are high risk.

**Study notes:** Treat this as data-driven codec implementation, not algorithmic logic. The comments like `/* 0xA0-0xA7 */` document table offsets and are useful for auditing index alignment. For binary/tooling study, these `static const` arrays contribute substantial `.rodata`; symbol names encode the page or lead byte and make table lookup patterns easy to identify in compiled output.
