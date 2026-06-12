# Chunk Research: chunk_1f82e145422d_0002

Source: `sources/linux/fs/nls/nls_cp932.c`, lines 4154-7934.

## Scope

This chunk is the tail half of the Linux NLS CP932/Shift-JIS conversion module. It begins mid-definition inside the Unicode page `u2c_6B` table and continues through the end of the source file. Most of the range is generated-style static lookup data for Unicode-to-CP932 conversion. The final section binds that data, the earlier charset-to-Unicode data, and ASCII case-folding tables into the kernel `struct nls_table` registered as charset `cp932` with alias `sjis`.

The file ends at line 7934, so this chunk also contains the module init/exit registration hooks and module metadata.

## APIs and Entry Points

- `u2c_6B` tail, plus `u2c_6C` through `u2c_9F`, `u2c_DC`, `u2c_F9`, `u2c_FA`, and `u2c_FF`: static `unsigned char` lookup pages indexed by low Unicode byte. Each logical Unicode code point entry stores two CP932 bytes at offsets `cl * 2` and `cl * 2 + 1`; `0x00, 0x00` is the unmapped sentinel.
- `page_uni2charset[256]`: dispatch table from high Unicode byte to the matching `u2c_*` page. It covers sparse Unicode pages including `0x03`, `0x04`, `0x20`-`0x26`, `0x30`, `0x32`, `0x33`, `0x4E`-`0x9F`, `0xDC`, `0xF9`, `0xFA`, and `0xFF`.
- `charset2lower[256]` and `charset2upper[256]`: byte-oriented case maps supplied to VFS/NLS users. They only fold ASCII letters; CP932 bytes `0x80`-`0xFF` are identity-mapped.
- `uni2char(const wchar_t uni, unsigned char *out, int boundlen)`: kernel NLS callback converting one Unicode code point to one or two CP932 bytes.
- `char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)`: kernel NLS callback converting one CP932 byte sequence to one Unicode code point.
- `table`: `struct nls_table` advertising `.charset = "cp932"`, `.alias = "sjis"`, the two conversion callbacks, and the case maps.
- `init_nls_cp932()` and `exit_nls_cp932()`: module lifecycle hooks calling `register_nls(&table)` and `unregister_nls(&table)`.
- `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(sjis)` expose this as the kernel NLS module for Shift-JIS.

## Control Flow

Most of the chunk has no executable control flow; it is static table initialization.

`uni2char()` performs these branches:

- Rejects empty output buffers with `-ENAMETOOLONG`.
- Handles Unicode halfwidth katakana and related fullwidth forms `U+FF61` through `U+FF9F` as one CP932 byte by adding `0x40`, producing `0xA1` through `0xDF`.
- Uses `page_uni2charset[ch]` when the high Unicode byte has a table. The callback requires at least two output bytes before reading the per-page entry, emits `uni2charset[cl * 2]` and `[cl * 2 + 1]`, returns `2` for nonzero mappings, and returns `-EINVAL` for `0x00,0x00`.
- Handles high byte `0x00` separately: ASCII `U+0000` through `U+007F` maps to one identical byte; `U+00A0` through `U+00FF` can map through the earlier `u2c_00hi` table; unsupported Latin-1 values return `-EINVAL`.
- Any other Unicode page returns `-EINVAL`.

`char2uni()` performs the inverse dispatch:

- Rejects empty input buffers with `-ENAMETOOLONG`.
- Maps ASCII bytes `0x00` through `0x7F` directly to the same Unicode value.
- Maps one-byte CP932 halfwidth katakana range `0xA1` through `0xDF` to `U+FF61` through `U+FF9F` by subtracting `0x40` and ORing with `0xFF00`.
- Requires two input bytes for all other non-ASCII input.
- Uses the first CP932 byte as an index into the earlier `page_charset2uni` table and the second byte as the page offset. If the page exists and `cl` is nonzero, it returns the looked-up Unicode value unless that value is `0x0000`; otherwise it returns `-EINVAL`.

Module control flow is simple: module load calls `register_nls(&table)` and propagates that return code; module unload calls `unregister_nls(&table)`.

## State

All persistent state in this chunk is read-only conversion metadata except for the NLS registration side effect:

- Unicode-to-charset pages encode CP932 lead/trail byte pairs for many CJK, symbol, compatibility, and private/special Unicode pages. The chunk covers the second half of the dense CJK page run: the tail of Unicode page `0x6B`, pages `0x6C`-`0x9F`, special page `0xDC`, compatibility/private pages `0xF9` and `0xFA`, and fullwidth/halfwidth page `0xFF`.
- `u2c_FF` is structurally important: it maps fullwidth punctuation and alphanumerics to Shift-JIS bytes, maps `U+FF61`-style halfwidth values in the table for some entries, while `uni2char()` has a faster special case for `U+FF61`-`U+FF9F`.
- `u2c_DC` is intentionally tiny despite declaring `[512]`; C zero-initialization fills the rest, making all entries unmapped.
- `u2c_F9` and `u2c_FA` are sparse compatibility/private mapping pages with isolated CP932 extension mappings.
- `charset2lower` and `charset2upper` only alter ASCII A-Z/a-z. This means case-insensitive users of the NLS table do not case-fold Japanese bytes or fullwidth Latin code points at the byte-table level.
- `table` is the only object handed to outside kernel infrastructure. It contains pointers to static functions and tables in this compilation unit.

## Dependencies

- Kernel headers from the top of the file provide all external types/macros used here: `wchar_t`, `struct nls_table`, `register_nls`, `unregister_nls`, `module_init`, `module_exit`, `MODULE_*`, `__init`, `__exit`, `ENAMETOOLONG`, and `EINVAL`.
- `char2uni()` depends on `page_charset2uni` and all `c2u_*` tables defined before this chunk. The source line range only contains uses of those objects, not their definitions.
- `uni2char()` depends on earlier Unicode-to-charset pages `u2c_03`, `u2c_04`, `u2c_20`-`u2c_6A`, and `u2c_00hi` defined before this chunk. It also depends on this chunk's `u2c_6B` tail and later `u2c_*` pages through `page_uni2charset`.
- The conversion contract is the Linux NLS callback ABI: positive return values are consumed input/output byte counts, while negative values are errno-style failures.
- The module depends on the kernel NLS registry to route filesystem charset requests for `cp932` or alias `sjis` to this table.

## Risks and Edge Cases

- The chunk begins at line 4154 inside `u2c_6B`; the first half of that table is outside the chunk. Any validation of Unicode page `0x6B` must combine both chunks.
- The table declarations mostly use `[512]` but several late sparse pages initialize far fewer bytes. This is valid C because the rest is zero-initialized, but scripts that infer valid low-byte ranges from visible initializer length can misread the data.
- `uni2char()` checks `boundlen < 2` before detecting that a table entry is unmapped. A Unicode value from a supported page with no CP932 mapping returns `-ENAMETOOLONG` when only one output byte is available, even though it would return `-EINVAL` with a two-byte buffer.
- For `ch == 0` and `cl >= 0xA0`, `uni2char()` writes `out[0]` and `out[1]` from `u2c_00hi` without first checking `boundlen >= 2`. The only prior guard is `boundlen <= 0`. This is an apparent buffer-bound risk in this code path if a caller passes `boundlen == 1` for Latin-1 values `U+00A0`-`U+00FF`.
- `char2uni()` treats second byte `0x00` as invalid before table lookup. This is consistent with multibyte CP932 encoding but means table entries at offset zero cannot be represented through that path.
- Both conversion functions use `0x0000` / `0x00,0x00` as unmapped sentinels. ASCII NUL is only supported through the explicit ASCII path, not through page tables.
- The callbacks do not validate `out`, `rawstring`, or `uni` pointers. They rely on kernel NLS callers to pass valid storage.
- The fullwidth/halfwidth special casing in `uni2char()` must remain consistent with `char2uni()`'s `0xA1`-`0xDF` shortcut and with entries in `u2c_FF`; drift would create asymmetric round trips.
- The case maps are byte-only and ASCII-only. That is probably intentional for NLS filename folding, but it should not be mistaken for Unicode case folding.

## Unresolved Cross-Chunk References

- The definitions of `page_charset2uni`, every `c2u_*` charset-to-Unicode page, and `u2c_00hi` are in earlier lines and are required to fully understand `char2uni()` and the Latin-1 branch of `uni2char()`.
- The definitions of `u2c_03` through the first half of `u2c_6B` are in earlier chunks. `page_uni2charset` references them directly, so a per-file report must merge those chunks before claiming complete Unicode-to-CP932 coverage.
- This chunk does not show the includes at lines 10-14, so the exact external declarations for NLS registration and errno values are outside the requested range.
- The kernel callers that enforce buffer sizing and pointer validity are outside this file. That is especially relevant to the `boundlen == 1` Latin-1 branch noted above.
- The generated source of these mapping tables is not visible here, so correctness against the CP932 standard or Windows-31J compatibility mappings cannot be proven from this chunk alone.
