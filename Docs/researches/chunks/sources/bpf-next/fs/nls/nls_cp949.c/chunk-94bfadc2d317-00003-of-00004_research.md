## `sources/bpf-next/fs/nls/nls_cp949.c`

This chunk is table data for CP949/NLS character conversion. It contains `static const unsigned char` lookup tables named `u2c_7B` through `u2c_9F`, then `u2c_AC` through a partial `u2c_C6`. The `u2c` naming and table shape indicate Unicode-to-codepage mappings: each Unicode low-byte index maps to two output bytes, with `0x00, 0x00` representing no CP949 mapping.

Important visible structure:

- Each table is 512 bytes, storing 256 two-byte mappings for one Unicode high-byte page.
- Comments like `/* 0x40-0x43 */` mark four low-byte Unicode positions per eight data bytes.
- Sparse tables in the `0x7B`-`0x9F` range mostly contain Hanja/CJK mappings with many unmapped entries.
- Dense Hangul syllable tables start at `u2c_AC`; for example `u2c_AC[0]` maps the first visible syllable page entry to `0xB0, 0xA1`, and later entries include CP949 extension-byte ranges such as `0x81, 0x41`.
- No conversion functions, module declarations, includes, or registration code are visible in this chunk.

Dependencies are not explicit in the visible code. These arrays have internal linkage via `static` and are likely consumed by conversion logic elsewhere in the same file. Their integration role is data-plane critical: lookup correctness determines filename/text conversion behavior for CP949 in Linux NLS users.

Risks center on table integrity. A single wrong byte silently corrupts character conversion; swapped byte order would emit invalid or wrong CP949 sequences; a missing `0x00, 0x00` can make an unmapped Unicode code point appear valid. Because this is generated-looking static data, manual edits are especially risky unless checked against an authoritative mapping source and round-trip tests.

Study notes: read each table as “Unicode page `0xNN`, low byte `0xXX`, two output bytes.” The visible Hangul region shows the core CP949/Korean mapping pattern, while the sparse earlier pages show compatibility/CJK mappings. The chunk ends mid-`u2c_C6`, so array completion and any dispatch table or conversion functions are outside this partial view.
