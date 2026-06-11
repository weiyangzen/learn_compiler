## `sources/bpf-next/fs/nls/nls_cp950.c`

This chunk is the tail of the Linux kernel NLS implementation for CP950/Big5 Traditional Chinese. It consists mostly of Unicode-to-charset lookup tables plus the runtime conversion hooks registered as an `nls_table`.

Important symbols:

- `u2c_93` through `u2c_9F`, `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FE`, `u2c_FF`: static 512-byte mapping pages from Unicode low byte to two-byte CP950 output. Each logical Unicode code point in a page uses two bytes at `cl * 2`.
- `page_uni2charset[256]`: dispatch table indexed by Unicode high byte. Non-`NULL` entries point to the relevant `u2c_XX` page table.
- `charset2lower[256]` / `charset2upper[256]`: byte-wise case folding tables. Only ASCII letters are folded; bytes `0x80` and above map to themselves.
- `uni2char()`: converts one `wchar_t` Unicode code point to CP950 bytes.
- `char2uni()`: converts one CP950 byte sequence to Unicode using `page_charset2uni`, which is referenced here but defined outside this chunk.
- `table`: registers charset `"cp950"` with alias `"big5"`.
- `init_nls_cp950()` / `exit_nls_cp950()`: module registration lifecycle using `register_nls()` and `unregister_nls()`.

Dependencies visible in this chunk are kernel NLS APIs and module infrastructure: `struct nls_table`, `register_nls`, `unregister_nls`, `module_init`, `module_exit`, `MODULE_*` macros, and error codes such as `-ENAMETOOLONG` and `-EINVAL`. `char2uni()` depends on the reverse mapping table `page_charset2uni`, not included in this chunk.

Integration role: this module provides filesystem/name-translation support for CP950/Big5. The VFS/NLS layer calls `uni2char` and `char2uni` through the registered `nls_table`, while consumers can locate it by charset name `cp950` or alias `big5`.

Risks and edge cases:

- `uni2char()` requires `boundlen > 1` for mapped Unicode pages because all table entries are treated as two-byte charset output. ASCII fallback is only allowed when `ch == 0 && cl != 0`.
- A table entry of `0x00, 0x00` means unmapped and returns `-EINVAL`.
- `char2uni()` treats `boundlen == 1` as a single-byte character immediately, without checking whether the byte could be a lead byte needing a second byte.
- For `boundlen >= 2`, if `page_charset2uni[ch]` is missing or `cl == 0`, it falls back to single-byte Unicode `ch`.
- The visible chunk begins mid-table declaration (`ned char u2c_93...`), so earlier declarations and includes are unavailable here.

Study notes: the design is table-driven and intentionally simple: split Unicode by high byte, use dense 256-entry pages, and represent absence with zero pairs. The reverse path likely mirrors this with `page_charset2uni`. Case conversion is not locale-aware for Big5 characters; it only normalizes ASCII letters.
