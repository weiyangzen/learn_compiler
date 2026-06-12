# Chunk Research: chunk_ff197b151f27_0004

Source path: `sources/linux/fs/nls/nls_cp949.c`
Line range: 12444-13947

## Scope

This chunk is the final portion of the CP949/EUC-KR NLS implementation. It starts inside the generated Unicode-to-charset table `u2c_C6`, completes the remaining generated reverse mapping tables through selected Unicode high-byte pages, builds the `page_uni2charset` dispatcher, defines byte case-folding tables, implements the `uni2char` and `char2uni` callbacks, and registers the resulting `struct nls_table` as a loadable Linux NLS module.

The range is mostly static generated data. The executable code is limited to the two conversion callbacks and module init/exit registration wrappers.

## APIs And Data Defined

Visible generated Unicode-to-charset tables:

- Tail of `u2c_C6`: the chunk begins at Unicode low-byte offsets `0x94-0xff` for high byte `0xc6`; the declaration and earlier entries are before this chunk.
- Complete dense 512-byte tables `u2c_C7` through `u2c_D7`: each table maps one Unicode high-byte page to 256 two-byte CP949 sequences by indexing `low_byte * 2`.
- Sparse table `u2c_DC`: explicitly initializes only the first four low-byte entries to `0x00,0x00`, leaving the rest zero-filled by C static initialization.
- Dense table `u2c_F9`: maps Unicode page `0xf9` to CP949 byte pairs.
- Sparse table `u2c_FA`: explicitly initializes low-byte offsets `0x00-0x2f`, with zero pairs marking unmappable entries and omitted entries zero-filled.
- Sparse table `u2c_FF`: maps fullwidth/presentation-form Unicode page entries, including fullwidth ASCII-like symbols and Hangul jamo ranges, with zero pairs for unmappable gaps.

Dispatcher and case tables:

- `page_uni2charset[256]` maps a Unicode high byte to the corresponding `u2c_*` table or `NULL` when no table exists. It references many `u2c_*` arrays defined before this chunk and several arrays defined in this chunk.
- `charset2lower[256]` lowercases only ASCII bytes `A-Z` to `a-z`; bytes `0x80-0xff` map to themselves.
- `charset2upper[256]` uppercases only ASCII bytes `a-z` to `A-Z`; bytes `0x80-0xff` map to themselves.

Callable NLS APIs implemented in this chunk:

- `uni2char(wchar_t uni, unsigned char *out, int boundlen)`: converts a 16-bit Unicode plane-0 code point to either a two-byte CP949 sequence or a one-byte ASCII/control sequence.
- `char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)`: converts one or two CP949 bytes to a 16-bit Unicode code point.
- `table`: a `struct nls_table` with charset `"cp949"`, alias `"euc-kr"`, the conversion callbacks, and the byte case maps.
- `init_nls_cp949()` and `exit_nls_cp949()`: module entry/exit hooks registering and unregistering `table`.
- Module metadata: `MODULE_DESCRIPTION`, dual BSD/GPL license, and `MODULE_ALIAS_NLS(euc-kr)`.

## Control Flow

`uni2char` flow:

1. Rejects `boundlen <= 0` with `-ENAMETOOLONG`.
2. Splits the `wchar_t` into `ch = high byte` and `cl = low byte`.
3. Looks up `page_uni2charset[ch]`.
4. If a page table exists, requires at least two output bytes, copies `table[cl * 2]` and `table[cl * 2 + 1]` into `out[0..1]`, rejects the all-zero pair as `-EINVAL`, and returns `2`.
5. If no page table exists but `ch == 0` and `cl != 0`, emits the low byte as a single-byte character and returns `1`.
6. Otherwise returns `-EINVAL`.

`char2uni` flow:

1. Rejects `boundlen <= 0` with `-ENAMETOOLONG`.
2. If only one byte is available, directly returns that byte as Unicode and consumes one byte.
3. With at least two bytes, reads `ch = rawstring[0]` and `cl = rawstring[1]`.
4. Looks up `page_charset2uni[ch]`, which is defined earlier in the file.
5. If a lead-byte page exists and `cl` is nonzero, converts through `charset2uni[cl]`, rejects `0x0000` as `-EINVAL`, and returns `2`.
6. Otherwise treats `ch` as a single-byte character, stores it in `*uni`, and returns `1`.

Module flow:

1. `module_init(init_nls_cp949)` calls `register_nls(&table)` when the module is loaded.
2. `module_exit(exit_nls_cp949)` calls `unregister_nls(&table)` when unloaded.
3. Filesystems and NLS callers obtain this table through the shared NLS registry by charset or alias and invoke the callback pointers in `struct nls_table`.

## State And Data Effects

The mapping arrays and case tables are static read-only data. They do not mutate runtime state.

The only global mutable state touched by this chunk is the kernel NLS registry outside this file. `register_nls(&table)` inserts the local table into the registry, and `unregister_nls(&table)` removes it. After registration, filesystem code using NLS conversion may call `table.uni2char`, `table.char2uni`, `table.charset2lower`, or `table.charset2upper`.

The conversion functions write only through caller-provided output pointers:

- `uni2char` writes one or two bytes to `out` only after the output length check passes for that path.
- `char2uni` writes one `wchar_t` to `*uni` after validating the input length is positive.

The zero pair `0x00,0x00` is the reverse-table sentinel for "unmappable Unicode code point" in `uni2char`. The forward table sentinel is `0x0000` in `page_charset2uni` pages outside this chunk.

## Dependencies

- `include/linux/nls.h` defines `wchar_t`, `struct nls_table`, callback signatures, `register_nls`, `unregister_nls`, and `MODULE_ALIAS_NLS`.
- `include/linux/errno.h` provides `-ENAMETOOLONG` and `-EINVAL`.
- `include/linux/module.h` provides module registration and metadata macros.
- Earlier chunks of `nls_cp949.c` define `page_charset2uni`, all `c2u_*` forward mapping pages, and many `u2c_*` reverse mapping pages referenced by `page_uni2charset`.
- The generated Microsoft CP949 mapping data noted in the file header is the semantic source for the table contents.
- Runtime consumers are generic Linux NLS users, especially filesystem name-conversion paths that call `nls_table->uni2char`, `nls_table->char2uni`, `nls_tolower`, and `nls_toupper`.

## Risks And Invariants

- Table indexing depends on each `u2c_*` entry storing exactly two bytes per low-byte Unicode value. Any missing or extra initializer shifts subsequent mappings.
- The chunk starts mid-table. `u2c_C6` cannot be validated from this chunk alone because offsets `0x00-0x93` and the declaration are outside the requested range.
- `page_uni2charset` is the central reverse lookup map. A missing pointer makes an entire Unicode high-byte page unencodable except for ASCII fallback; a wrong pointer silently encodes code points through the wrong table.
- Sparse tables rely on C zero-fill plus the all-zero-pair rejection in `uni2char`. Adding explicit nonzero pairs in omitted regions changes which Unicode code points are considered representable.
- `uni2char` requires two output bytes for any non-ASCII mapped Unicode value and returns `-ENAMETOOLONG` before writing if `boundlen <= 1`.
- `uni2char` intentionally does not encode Unicode NUL through the ASCII fallback because it requires `cl != 0`; `nls_nullsize()` in `nls.h` therefore falls back to a one-byte null terminator if this callback returns an error for `uni == 0`.
- `char2uni` treats a single available byte as a valid single-byte character even if it could be a CP949 lead byte. Multi-byte callers must pass enough remaining bytes to distinguish valid double-byte sequences from fallback single-byte handling.
- `char2uni` accepts a zero second byte as fallback to single-byte `ch` because the double-byte branch requires `cl` to be nonzero.
- Case conversion is ASCII-only. Korean, fullwidth, and other high-bit CP949 bytes are left unchanged, which is consistent with these byte tables but limits case-insensitive comparison to ASCII letters.

## Unresolved Cross-Chunk References

- The beginning of `u2c_C6` is before line 12444, so the full Unicode page `0xc6` reverse mapping is split across chunks.
- `page_uni2charset` references `u2c_01` through `u2c_C6` and other earlier tables not defined in this chunk.
- `char2uni` depends on `page_charset2uni` and the `c2u_*` forward mapping tables defined earlier; this chunk only contains the use site.
- The include directives and generated-table provenance comment are outside this chunk, although they define the file-level context and required headers.
- The NLS registry implementation in `fs/nls/nls_base.c` owns duplicate-name checks, module ownership, and lookup behavior for `register_nls`, `unregister_nls`, and `load_nls`.
- Concrete filesystem call paths are outside this chunk; this report can identify callback contracts but not every mount option or pathname conversion path that may select `"cp949"` or `"euc-kr"`.
