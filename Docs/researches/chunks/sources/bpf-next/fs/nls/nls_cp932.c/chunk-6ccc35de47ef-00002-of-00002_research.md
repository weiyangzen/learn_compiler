## `sources/bpf-next/fs/nls/nls_cp932.c`

This chunk is the latter half of the Linux NLS table implementation for Japanese CP932 / Shift-JIS. Most of the visible code is generated-style static lookup data mapping Unicode pages to CP932 byte pairs, followed by the actual conversion callbacks and module registration.

Important symbols:

- `u2c_6C` through `u2c_9F`, plus sparse pages `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FF`: Unicode-to-charset tables. Each table is indexed by the low Unicode byte and stores two output bytes per codepoint, so `uni2charset[cl * 2]` / `[cl * 2 + 1]`.
- `page_uni2charset[256]`: dispatch table keyed by Unicode high byte. `NULL` pages mean no table exists for that Unicode block.
- `charset2lower` / `charset2upper`: byte-wise case folding tables. Only ASCII letters are folded; bytes `0x80`-`0xff` map to themselves.
- `uni2char()`: converts a `wchar_t` Unicode codepoint into CP932 bytes, with explicit buffer-length checks.
- `char2uni()`: converts raw CP932/SJIS bytes back to Unicode, using ASCII, halfwidth kana, and `page_charset2uni`.
- `table`: `struct nls_table` wiring charset name `"cp932"`, alias `"sjis"`, conversion functions, and case tables into the NLS subsystem.
- `init_nls_cp932()` / `exit_nls_cp932()`: module lifecycle hooks around `register_nls()` and `unregister_nls()`.

Dependencies visible in the chunk include the kernel NLS API (`struct nls_table`, `register_nls`, `unregister_nls`, `MODULE_ALIAS_NLS`), module init/exit macros, errno values such as `-ENAMETOOLONG` and `-EINVAL`, and earlier tables not shown here such as `page_charset2uni`, `u2c_00hi`, and earlier `u2c_*` pages.

The conversion logic has three main paths. ASCII Unicode `U+0000`-`U+007F` maps directly to one byte. Halfwidth katakana-like fullwidth page entries are handled specially: Unicode page `0xFF` with low byte `0x61`-`0x9F` maps to a single CP932 byte by adding `0x40`, and the reverse path maps CP932 bytes `0xA1`-`0xDF` to `0xFF00 | (byte - 0x40)`. All other supported Unicode pages use two-byte lookup tables, with `0x00,0x00` as the invalid sentinel.

Integration role: this file is a loadable/built-in charset provider for filesystem name conversion. Once registered, kernel code using NLS `"cp932"` or alias `"sjis"` can translate filenames between Unicode and CP932/SJIS byte sequences.

Risks and edge cases:

- The lookup tables are correctness-critical and hard to review manually; a single wrong byte pair changes filesystem-visible name encoding.
- `uni2char()` requires `boundlen >= 2` before table lookup even if a specific entry might be invalid; callers with one-byte buffers only succeed for ASCII and special halfwidth cases.
- `char2uni()` rejects incomplete multibyte sequences with `-ENAMETOOLONG`, and rejects unmapped table entries with `-EINVAL`.
- `char2uni()` checks `charset2uni && cl`; a second byte of `0x00` is always invalid for multibyte mapping.
- Case folding is ASCII-only, so Japanese/fullwidth letter case behavior is intentionally not normalized here.

Study notes: read the tables as dense ABI data, not algorithmic logic. The core design is page dispatch plus fixed-width indexing, which keeps conversion fast and branch-light. For compiler or binary-tooling study, this is a good example of large `static const` data dominating object size, with small exported behavior through function pointers in `struct nls_table`.
