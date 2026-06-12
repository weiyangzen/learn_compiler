# Chunk Research: chunk_4020f457e1c7_0003

Source: `sources/linux/fs/nls/nls_cp950.c`  
Line range: 8288-9483

## Scope

This chunk covers the tail of the CP950/Big5 Unicode-to-charset mapping data and the runtime NLS registration glue. It begins one line after the declaration of `u2c_93`, so lines 8288-8353 are the contents and closing brace of `static const unsigned char u2c_93[512]` declared just before this chunk at line 8287. It then defines additional reverse mapping pages `u2c_94` through `u2c_9F`, `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FE`, and `u2c_FF`, wires them into `page_uni2charset`, defines ASCII-only case-folding tables, implements the `uni2char` and `char2uni` callbacks, and registers the `cp950` NLS table with alias `big5`.

## APIs And Entry Points

- `static int uni2char(const wchar_t uni, unsigned char *out, int boundlen)` converts one Unicode code point to one or two CP950 bytes. It is exported to the kernel NLS layer through `table.uni2char`.
- `static int char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)` converts one CP950 byte sequence to one Unicode code point. It is exported through `table.char2uni`.
- `static struct nls_table table` declares the NLS charset metadata: `.charset = "cp950"`, `.alias = "big5"`, callback pointers, and case-conversion tables.
- `static int __init init_nls_cp950(void)` calls `register_nls(&table)` during module initialization.
- `static void __exit exit_nls_cp950(void)` calls `unregister_nls(&table)` during module unload.
- `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(big5)` provide Linux module integration and lookup aliasing.

## Mapping Data

- `u2c_93` is partially visible in this chunk. Its declaration is outside the requested range, but its entries map Unicode page `0x93xx` low-byte indexes to two-byte CP950 sequences. `0x00, 0x00` pairs mark unmapped Unicode points.
- `u2c_94` through `u2c_9F` provide the same two-byte reverse mapping layout for Unicode pages `0x94xx` through `0x9Fxx`.
- `u2c_DC` is a sparse page with only the first four bytes shown, effectively a mostly empty Unicode page mapping.
- `u2c_F9`, `u2c_FA`, `u2c_FE`, and `u2c_FF` cover compatibility/private/fullwidth-related Unicode pages used by CP950. `u2c_F9` is dense and includes compatibility mappings; `u2c_FA` is short and sparse; `u2c_FE` and `u2c_FF` include punctuation, fullwidth symbols, and ASCII-like fullwidth forms.
- Each `u2c_*[512]` table stores 256 two-byte results. `uni2char` computes `cl * 2` and `cl * 2 + 1`, where `cl` is the low byte of the Unicode code point.
- `page_uni2charset[256]` is the high-byte dispatch table for reverse conversion. It maps selected Unicode high bytes to `u2c_*` pages and leaves unsupported pages as `NULL`.
- `charset2lower[256]` and `charset2upper[256]` only fold ASCII letters. Bytes `0x80` through `0xFF` are identity-mapped, which avoids case folding multibyte CP950 lead/trail bytes.

## Control Flow

`uni2char`:

1. Rejects nonpositive output capacity with `-ENAMETOOLONG`.
2. Splits `uni` into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
3. Looks up `page_uni2charset[ch]`.
4. If a reverse page exists, requires at least two output bytes, copies the two-byte pair at `cl * 2`, rejects `0x00, 0x00` as unmapped with `-EINVAL`, and returns `2`.
5. If no reverse page exists and the Unicode high byte is zero with a nonzero low byte, emits a single ASCII byte and returns `1`.
6. Otherwise returns `-EINVAL`.

`char2uni`:

1. Rejects nonpositive input length with `-ENAMETOOLONG`.
2. If only one byte is available, treats it as a single-byte character, assigns it directly to `*uni`, and returns `1`.
3. Reads `ch = rawstring[0]` and `cl = rawstring[1]`.
4. Dispatches through `page_charset2uni[ch]`, which is defined earlier in the file.
5. If the lead-byte page exists and `cl` is nonzero, reads `charset2uni[cl]`, rejects `0x0000` as unmapped with `-EINVAL`, and returns `2`.
6. Otherwise treats `ch` as a single-byte character, writes it to `*uni`, and returns `1`.

Module flow is minimal: initialization registers the static `table`, and exit unregisters the same object.

## State And Dependencies

- All mapping and case tables in this chunk are `static const`, except `table`, which is a static `struct nls_table` containing pointers to the callbacks and tables.
- The chunk depends on earlier file definitions for `page_charset2uni` and all `c2u_*` charset-to-Unicode tables used by `char2uni`.
- `page_uni2charset` references many `u2c_*` tables defined before this chunk (`u2c_02`, `u2c_03`, `u2c_20` through `u2c_92`) and the tables defined in this chunk (`u2c_93` through `u2c_FF` selected pages).
- Kernel dependencies come from earlier includes: `wchar_t`, `struct nls_table`, `register_nls`, `unregister_nls`, `module_init`, `module_exit`, error codes such as `-EINVAL` and `-ENAMETOOLONG`, and module metadata macros.

## Risks And Edge Cases

- The requested line range starts inside `u2c_93`, so a reader of only this chunk cannot see the table declaration. Any merged report should connect line 8288 back to line 8287.
- `uni2char` only considers the low 16 bits of `wchar_t`; code points above `0xFFFF` are truncated by the `ch`/`cl` split and may incorrectly probe a BMP page rather than being rejected explicitly.
- Unicode `U+0000` is not encoded by the ASCII fallback because it requires `cl` to be nonzero; zero maps to `-EINVAL` unless a page table entry handles it, which this file does not appear to do for high byte zero.
- `char2uni` treats any one-byte input as valid direct Unicode, including bytes that could be CP950 lead bytes if more input were available. This is conventional for bounded NLS callbacks but can defer malformed/truncated multibyte detection to callers.
- For two-byte input, if `rawstring[0]` is not a known CP950 lead byte or `rawstring[1]` is zero, `char2uni` falls back to single-byte output for `rawstring[0]` instead of rejecting the pair.
- The mapping tables use `0x00, 0x00` and `0x0000` sentinels, so a legitimate mapping to NUL cannot be represented.
- Several Unicode compatibility mappings in pages `0xF9xx`, `0xFAxx`, `0xFExx`, and `0xFFxx` can be duplicate or compatibility-equivalent to mappings elsewhere. Round-trip behavior depends on the generated table choices across both directions.

## Unresolved Cross-Chunk References

- Declaration and first context for `u2c_93` are outside this chunk at line 8287.
- `page_charset2uni` and all `c2u_*` forward mapping pages used by `char2uni` are outside this chunk.
- Earlier reverse pages referenced by `page_uni2charset` (`u2c_02` through `u2c_92`) are outside this chunk, so full Unicode-to-CP950 coverage cannot be assessed here alone.
- The generated-source provenance comment and include list are outside this chunk but explain that the tables were automatically generated from Microsoft charset data and provide the Linux API dependencies.
