# Research: sources/bpf-next/fs/nls/nls_cp950.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/fs/nls/nls_cp950.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp950.c/chunk-64e1c8de5d94-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp950.c/chunk-64e1c8de5d94-00002-of-00003_research.md` |
| 3 | 524288-593914 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp950.c/chunk-64e1c8de5d94-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-64e1c8de5d94-00001-of-00003`

## `sources/bpf-next/fs/nls/nls_cp950.c`

**Purpose:** This chunk is the beginning and most of the static data for Linux kernel NLS charset `cp950`, mapping between CP950/Big5-style byte sequences and Unicode `wchar_t` values. The file is generated from Microsoft charset data per the header comment.

**Important symbols/configuration:** It defines many `static const wchar_t c2u_XX[256]` tables, where `XX` is a CP950 lead byte page such as `A1` through `F9`. Entries are Unicode code points; `0x0000` marks unmapped/invalid slots. `page_charset2uni[256]` indexes those page tables by lead byte and leaves unsupported pages as `NULL`, including visible holes such as `C7`, `C8`, and `FA`-`FF`. Reverse mapping starts with `static const unsigned char u2c_XX[512]` tables, where each Unicode page table stores 256 two-byte CP950 outputs as byte pairs; zero pairs indicate no mapping. Visible reverse pages include symbols/punctuation pages `02`, `03`, `20`-`26`, CJK/symbol pages `30`-`33`, and CJK ideograph pages beginning `4E`-`53` with `u2c_53` truncated in this chunk.

**Dependencies:** Includes kernel module/NLS headers: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`. This chunk shows data only; conversion functions and NLS registration, if present, are outside the visible portion.

**Integration role:** These tables are the ABI-relevant lookup data used by CP950 filesystem filename encoding conversion. `page_charset2uni` is the forward dispatch table for multibyte CP950 to Unicode. The `u2c_*` arrays are reverse lookup pages for Unicode to CP950 byte sequences.

**Risks:** The file is generated and table-heavy, so small manual edits are hard to review and can silently corrupt filename conversion. `0x0000` is overloaded as “unmapped” in tables, so conversion code must distinguish actual NUL handling elsewhere. Reverse mappings may encode compatibility or duplicate choices, so round-trip behavior is table-defined rather than algorithmic. The visible chunk is partial: no conversion routines, module metadata, registration, or complete reverse table set are visible here.

**Study notes:** Read the table layout as byte-page dispatch, not ordinary code flow. For forward lookup, high byte selects `c2u_XX` through `page_charset2uni`; low byte indexes the selected 256-entry table. For reverse lookup, Unicode high byte selects `u2c_XX`; Unicode low byte indexes a two-byte pair. The early `A1`-`A3` pages cover punctuation, fullwidth forms, Greek, bopomofo, and symbols; later pages are mostly CJK ideographs, with CP950 extension mappings visible in `C9` onward.

### Chunk 2: `chunk-64e1c8de5d94-00002-of-00003`

## `sources/bpf-next/fs/nls/nls_cp950.c`

This chunk is a generated-style Unicode-to-CP950 mapping table for the Linux NLS layer. It contains `static const unsigned char` arrays named by Unicode high byte, such as `u2c_54`, `u2c_55`, through the visible `u2c_92` region, with each table holding 512 bytes: 256 two-byte CP950 results indexed by the Unicode low byte.

Important symbols are the `u2c_XX` arrays. Each pair maps one Unicode code point `U+XXYY` to a CP950 byte pair; for example, an entry in `u2c_54` at low-byte offset comments like `/* 0x00-0x03 */` corresponds to code points in the `U+5400` range. `0x00, 0x00` marks an unmapped code point. The mapping values are mostly Big5/CP950 lead/trail pairs such as `0xA6, 0x53`, `0xD4, 0xA1`, or `0xF9, ...`.

There is no executable logic, build option, or external dependency visible in this chunk. The arrays are file-local via `static const`, so they are implementation data rather than exported ABI symbols. Their integration role is as dense lookup data for conversion routines elsewhere in the same source file, not visible here, likely converting Unicode characters into CP950 bytes for filesystem charset handling.

Risks are mostly data integrity risks: off-by-one placement, malformed pair ordering, accidental edits to `0x00, 0x00` holes, or wrong table size would silently corrupt character conversion. Since this chunk begins in the middle of a prior table and ends at a truncated declaration, syntax completeness and actual lookup indexing cannot be verified from this view. Behavior changes here could affect filename encoding/decoding compatibility for users relying on CP950.

Study notes: read each table as `u2c_<unicode high byte>[low_byte * 2]`. The comments label low-byte ranges, not CP950 byte ranges. Large all-zero spans are intentional unmapped Unicode ranges. Treat this as generated reference data; manual edits should be validated against an authoritative CP950 mapping and round-trip tests.

### Chunk 3: `chunk-64e1c8de5d94-00003-of-00003`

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
