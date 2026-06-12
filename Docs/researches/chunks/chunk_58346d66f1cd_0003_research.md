# Chunk Research: chunk_58346d66f1cd_0003

Source path: `sources/linux/fs/nls/nls_cp936.c`
Line range: 8215-11112

## Scope

This chunk is the final slice of the CP936/GB2312 NLS translation module. It begins inside the tail of the `u2c_7A` Unicode-to-charset page table, defines the remaining reverse mapping pages, defines the reverse page directory and ASCII-only case-folding tables, and then contains the module's executable conversion and registration routines.

Most of the range is generated static translation data. The active runtime surface starts at `uni2char()` and `char2uni()` near the end of the chunk, then exposes those callbacks through a `struct nls_table` named `table`.

## APIs And Data Defined

- The chunk completes the final 16 Unicode low-byte entries of `u2c_7A` for Unicode page `0x7A`.
- It defines complete `static const unsigned char u2c_*[512]` pages for `0x7B` through `0x9F`, plus sparse/special pages `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FE`, and `u2c_FF`.
- Each `u2c_*` table maps one Unicode high byte to 256 two-byte CP936 slots. The lookup index is `low_byte * 2`, and a pair of `0x00, 0x00` means no valid charset mapping, except where `uni2char()` handles single-byte ASCII separately.
- `page_uni2charset[256]` maps Unicode high-byte pages to the appropriate `u2c_*` table or `NULL`. It references both earlier tables outside this chunk (`u2c_00` through `u2c_7A`) and tables defined here.
- `charset2lower[256]` and `charset2upper[256]` define byte-level case conversion for the registered NLS table. Only ASCII letters are folded; bytes `0x80` through `0xFF` map to themselves.
- `uni2char(const wchar_t uni, unsigned char *out, int boundlen)` converts Unicode to CP936 bytes.
- `char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)` converts CP936 bytes to Unicode.
- `table` registers the NLS charset name `cp936`, alias `gb2312`, conversion callbacks, and case conversion tables.
- `init_nls_cp936()` calls `register_nls(&table)`, and `exit_nls_cp936()` calls `unregister_nls(&table)`.
- `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(gb2312)` provide module metadata and loader hooks.

## Control Flow

`uni2char()` starts by rejecting non-positive output capacity with `-ENAMETOOLONG`. It then special-cases Unicode `U+20AC` and emits single byte `0x80`, which is the only non-ASCII single-byte exception documented in this function.

For Unicode page `0x00`, `uni2char()` looks up `u2c_00[cl * 2]` and `u2c_00[cl * 2 + 1]`. If that pair is zero and `cl < 0x80`, it emits the ASCII byte directly and returns `1`; if the pair is zero for non-ASCII, it returns `-EINVAL`. If the pair is nonzero, it requires at least two output bytes, writes both bytes, and returns `2`.

For all other Unicode pages, `uni2char()` selects a page table through `page_uni2charset[ch]`. A `NULL` page returns `-EINVAL`. A non-NULL page requires two bytes of output capacity, copies the selected two-byte pair, rejects `0x00, 0x00` as `-EINVAL`, and otherwise returns `2`.

`char2uni()` rejects non-positive input length with `-ENAMETOOLONG`. With `boundlen == 1`, it maps byte `0x80` to `U+20AC`; every other single byte maps directly to the same Unicode code point and returns `1`.

With at least two input bytes, `char2uni()` reads `ch = rawstring[0]` and `cl = rawstring[1]`, then probes `page_charset2uni[ch]`. If the high-byte page exists and `cl` is nonzero, it reads `charset2uni[cl]`, returns `-EINVAL` on `U+0000`, or returns `2` on success. If there is no page, or if the second byte is zero, the function falls back to the same single-byte behavior as above and returns `1`.

Module control flow is conventional: `module_init(init_nls_cp936)` registers the NLS table at load/init time, and `module_exit(exit_nls_cp936)` unregisters it at unload/exit time.

## State And Data Effects

- All mapping tables in this chunk are file-local static data. They are read-only except for `table`, which is a file-local `static struct nls_table` passed by address to the NLS core.
- Successful `uni2char()` calls mutate the caller-provided `out` buffer by writing either one byte for ASCII/Euro or two bytes for mapped CP936 characters.
- Successful `char2uni()` calls mutate the caller-provided `wchar_t *uni`.
- Error paths return negative errno values and do not guarantee that caller-provided output storage remains untouched; for example, `uni2char()` writes a two-byte table pair before checking whether it is `0x00, 0x00` in the nonzero page path.
- `register_nls(&table)` and `unregister_nls(&table)` mutate global NLS registry state managed by the Linux NLS core.
- Case folding state exposed through `table.charset2lower` and `table.charset2upper` only changes ASCII byte values. Multibyte CP936 lead/trail bytes are intentionally not folded.

## Dependencies

- Kernel headers: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`.
- NLS core APIs and types: `struct nls_table`, `register_nls()`, `unregister_nls()`, `module_init`, `module_exit`, and `MODULE_ALIAS_NLS`.
- Errno constants: `-ENAMETOOLONG` and `-EINVAL`.
- `wchar_t` storage semantics as used by Linux NLS conversion callbacks.
- Forward CP936-to-Unicode lookup pages `c2u_81` through `c2u_FE` and `page_charset2uni`, all defined before this chunk, are required by `char2uni()`.
- Earlier reverse Unicode-to-CP936 pages `u2c_00` through `u2c_7A` are required by `uni2char()` and are referenced by `page_uni2charset` in this chunk.
- External callers reach this code through the Linux filesystem/NLS layer after the `cp936` or `gb2312` charset is requested.

## Risks And Invariants

- The table layout invariant is strict: every `u2c_*` element is a byte pair, and `uni2char()` assumes the array has addressable positions through `cl * 2 + 1`. Partial initializers such as `u2c_DC`, `u2c_FA`, `u2c_FE`, and `u2c_FF` rely on C zero-initialization for the remainder.
- `0x00, 0x00` is the invalid sentinel for two-byte mappings. Any real mapping to two zero bytes would be impossible under the current control flow.
- `U+0000` is handled as legal CP936 byte `0x00` through the ASCII fallback in `uni2char()`, as called out by the nearby comment.
- The Euro mapping is asymmetric relative to ordinary table lookup: `U+20AC` maps to byte `0x80`, and byte `0x80` maps back to `U+20AC`; byte `0x80` is otherwise not treated as a multibyte lead byte here.
- `char2uni()` with `boundlen == 1` treats any non-Euro byte as a single-byte character, even if that byte could be a CP936 lead byte when more input is available. This is part of the visible callback behavior and can affect callers that feed truncated input.
- `char2uni()` treats a valid high-byte page plus `cl == 0` as a single-byte fallback, not as an invalid two-byte sequence.
- Generated table edits are high risk: one changed byte silently changes filename encoding behavior for every filesystem using this NLS table.
- `page_uni2charset` must stay synchronized with all available `u2c_*` definitions. A missing page pointer makes an otherwise present table unreachable; a stale pointer can send `uni2char()` to the wrong Unicode page.
- `page_charset2uni` is not `const` in the visible declaration before this chunk, while this chunk only reads it. Accidental mutation elsewhere would alter `char2uni()` behavior globally.
- The public NLS alias is `gb2312` even though the table description says CP936/GB2312. Consumers may select this module through either the primary charset name or module alias.

## Unresolved Cross-Chunk References

- The definition start and most entries of `u2c_7A` are in the previous chunk; this range only contains its final entries and closing brace.
- `u2c_00` through `u2c_7A` are defined before this chunk but are referenced by `page_uni2charset` and `uni2char()`.
- `c2u_81` through `c2u_FE` and `page_charset2uni` are defined before this chunk and are required to understand all `char2uni()` mappings.
- The generated source table from Microsoft mentioned in the file header is outside the repository context visible in this chunk, so exact mapping provenance cannot be validated here.
- Callers in the filesystem and NLS core that invoke `.uni2char`, `.char2uni`, `.charset2lower`, and `.charset2upper` are outside this source chunk.
