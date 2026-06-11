# Research: sources/bpf-next/fs/nls/nls_cp932.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/fs/nls/nls_cp932.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp932.c/chunk-6ccc35de47ef-00001-of-00002_research.md` |
| 2 | 262144-491223 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp932.c/chunk-6ccc35de47ef-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6ccc35de47ef-00001-of-00002`

## `sources/bpf-next/fs/nls/nls_cp932.c`

This chunk is the first half of a Linux kernel NLS charset module implementing CP932, Microsoft’s Shift-JIS variant. The visible code is almost entirely generated lookup data for byte-to-Unicode and Unicode-to-byte conversion. It includes kernel/NLS headers (`linux/module.h`, `linux/kernel.h`, `linux/string.h`, `linux/nls.h`, `linux/errno.h`) but the conversion functions and registration code are not visible in this chunk.

Important symbols are the static translation tables. `c2u_81`, `c2u_82`, etc. map CP932 lead-byte “pages” to Unicode `wchar_t` values indexed by trailing byte. `page_charset2uni[256]` is the dispatch table from a CP932 lead byte to the matching `c2u_*` page, with `NULL` for unmapped lead bytes. The mapped visible ranges include standard Shift-JIS lead pages `0x81-0x9F`, extended pages `0xE0-0xEA`, `0xED-0xEE`, and IBM/NEC extension pages `0xFA-0xFC`. A zero `0x0000` entry generally denotes an unmapped character slot.

The reverse direction begins with `u2c_*` tables: `u2c_00hi`, `u2c_03`, `u2c_04`, `u2c_20`, `u2c_21`, `u2c_22`, `u2c_23`, `u2c_24`, `u2c_25`, `u2c_26`, `u2c_30`, `u2c_32`, `u2c_33`, and many CJK high-byte pages starting at `u2c_4E` through the partial `u2c_6B`. These store two CP932 bytes per Unicode codepoint slot. `{0x00, 0x00}` means no encoding is available. The arrays are page-oriented by Unicode high byte; for example `u2c_30` covers U+3000-range punctuation, hiragana, and katakana mappings, while `u2c_4E` and later tables cover CJK ideographs.

Integration-wise, these tables are meant to back an `nls_table` implementation elsewhere in the same file, likely via charset-to-Unicode and Unicode-to-charset callback functions using `page_charset2uni` and a reverse-page dispatch table that is not fully visible here. The file’s ABI relevance is data-format stability: byte sequences must round-trip according to CP932 expectations, including vendor extensions and compatibility ideographs such as `FAxx` Unicode codepoints.

Risks are mostly data correctness and sentinel handling. Dense generated tables are hard to review manually, and a single wrong entry changes filename conversion behavior for filesystems using this NLS module. The tables contain duplicate-looking mappings and compatibility variants, so reverse mappings may not be one-to-one. Conversion code must distinguish ASCII/single-byte handling, invalid lead bytes, unmapped zero entries, and real NUL behavior; that logic is not visible in this chunk. The visible chunk also ends mid-`u2c_6B`, so the full reverse coverage and registration behavior cannot be assessed here.

Study notes: treat this file as generated table infrastructure rather than hand-written algorithmic code. Useful anchors are `page_charset2uni` for forward dispatch and the `u2c_*` arrays for reverse dispatch. When auditing or modifying it, compare against an authoritative CP932 mapping source and test representative cases across ASCII, half-width kana, punctuation, hiragana/katakana, JIS kanji, NEC/IBM extensions, and unmapped byte sequences.

### Chunk 2: `chunk-6ccc35de47ef-00002-of-00002`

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
