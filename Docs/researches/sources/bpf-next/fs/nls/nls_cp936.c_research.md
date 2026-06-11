# Research: sources/bpf-next/fs/nls/nls_cp936.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/fs/nls/nls_cp936.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp936.c/chunk-15ea75b82183-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp936.c/chunk-15ea75b82183-00002-of-00003_research.md` |
| 3 | 524288-698366 | `Docs/researches/chunks/sources/bpf-next/fs/nls/nls_cp936.c/chunk-15ea75b82183-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-15ea75b82183-00001-of-00003`

## `sources/bpf-next/fs/nls/nls_cp936.c`

This chunk is the start of the Linux NLS implementation for code page 936, containing generated CP936-to-Unicode translation tables. The file comment says the tables were generated from Microsoft charset data. Only table data is visible here; conversion functions, module registration, and reverse Unicode-to-CP936 tables are not present in this chunk.

Important symbols are the many `static const wchar_t c2u_XX[256]` arrays, starting at `c2u_81` and continuing through a partial `c2u_F1`. Each table appears keyed by the first CP936 byte (`0x81`, `0x82`, etc.), with the second byte indexing the 256-entry array. `0x0000` entries mark invalid, unmapped, or unused byte positions. Some arrays intentionally omit trailing initializer rows; because the arrays have explicit size `256`, C zero-initializes the remaining entries.

Dependencies are kernel/NLS headers: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`. In the visible chunk, only `wchar_t` table storage is used directly; the included NLS/module APIs are presumably used later in the file.

Integration role: this data is the lookup substrate for translating CP936 encoded filesystem names or text into Unicode inside the kernel NLS layer. The visible tables cover broad CJK ranges, punctuation/symbol pages, kana, Greek, Cyrillic, full-width ASCII, and common GBK/CP936 Chinese character mappings.

Risks are mostly data and boundary risks rather than algorithmic ones in this chunk. A single wrong table entry silently corrupts filename/text conversion. The generated layout is large and hard to review manually. `0x0000` is overloaded as “no mapping” in these multibyte tables, so callers must treat it as an invalid mapping rather than a valid Unicode NUL for table entries. Any indexing logic elsewhere must validate lead/trail bytes before or after lookup to avoid accepting sparse zero-filled slots.

Study notes: read this file as generated binary-compatibility data, not handwritten logic. The comments beside each row are the trail-byte offsets. For behavior, the next chunk should be checked for the dispatch table or conversion functions that select `c2u_XX`, handle ASCII/single-byte input, report errors, and register the charset with the kernel NLS subsystem.

### Chunk 2: `chunk-15ea75b82183-00002-of-00003`

## `sources/bpf-next/fs/nls/nls_cp936.c`

This chunk is table-driven charset conversion data for CP936/GBK-style NLS handling. It contains no executable conversion functions in the visible range, only static lookup tables used by code outside this chunk.

Important visible symbols:

- `c2u_F2` through `c2u_FE`: `static const wchar_t[256]` pages mapping CP936 lead-byte pages to Unicode code points. `0x0000` entries act as unmapped sentinels. Some pages, notably `c2u_F8` through `c2u_FE`, only initialize a prefix and rely on C zero-initialization for the rest.
- `page_charset2uni[256]`: high-byte dispatch table from charset byte page to the relevant `c2u_*` table. It maps pages `0x81` through `0xFE`, with `NULL` for unmapped/invalid pages.
- `u2c_00`, `u2c_01`, `u2c_02`, `u2c_03`, `u2c_04`, `u2c_20` through `u2c_26`, `u2c_30` through `u2c_33`, and many CJK pages `u2c_4E` through partial `u2c_7A`: `static const unsigned char[512]` tables mapping a Unicode page to two output CP936 bytes per code point.

Dependencies visible here are minimal: `wchar_t`, `NULL`, and C static array initialization. The tables are `static const`, so they should live in read-only data and are file-local. The conversion logic that indexes these arrays is not present in this chunk, but the structure implies two-stage lookup: high byte selects a page table, low byte selects the entry.

Integration role: this is the core data backing CP936 NLS conversion, likely called by filesystem filename encoding paths elsewhere in the same file. `page_charset2uni` supports byte-sequence-to-Unicode lookup; the `u2c_*` pages support Unicode-to-CP936 lookup.

Risks and study notes:

- Correctness is almost entirely data integrity. A single wrong initializer silently corrupts filename/text conversion.
- `0x0000` and `0x00,0x00` are sentinel-like values; conversion code must distinguish unmapped entries from valid mappings.
- The chunk begins mid-table and ends mid-`u2c_7A`, so table completeness and surrounding function behavior cannot be verified from this view.
- Reordering or regenerating these tables affects binary size/layout and conversion compatibility; tests should compare known CP936 round trips, invalid byte handling, and unmapped Unicode behavior.

### Chunk 3: `chunk-15ea75b82183-00003-of-00003`

## `sources/bpf-next/fs/nls/nls_cp936.c`

This chunk is the tail of the Linux NLS implementation for Simplified Chinese CP936/GB2312. Most of the visible code is generated/static lookup data mapping Unicode pages to CP936 byte pairs, followed by the conversion routines and module registration.

**Purpose:** provide bidirectional filename/string charset conversion between Unicode (`wchar_t`) and CP936 for kernel NLS consumers.

**Important symbols/configuration:**
- `u2c_7B` through `u2c_9F`, plus `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FE`, `u2c_FF`: Unicode-page-to-charset lookup tables. Each table stores two output bytes per low-byte index.
- `page_uni2charset[256]`: dispatch table indexed by Unicode high byte; `NULL` means unsupported page.
- `charset2lower[256]` / `charset2upper[256]`: byte-wise case folding tables. Only ASCII letters are folded; high bytes map to themselves.
- `uni2char()`: converts one Unicode code point to CP936 bytes.
- `char2uni()`: converts one CP936 byte sequence to Unicode.
- `table`: registers charset `"cp936"` with alias `"gb2312"` and conversion/case tables.
- `MODULE_ALIAS_NLS(gb2312)`: exposes module alias for NLS autoloading.

**Dependencies/integration role:**
- Uses kernel NLS infrastructure via `struct nls_table`, `register_nls()`, and `unregister_nls()`.
- Uses kernel module lifecycle macros `module_init()` and `module_exit()`.
- Depends on earlier file content for tables referenced here but not defined in this chunk, especially `u2c_00` through earlier Unicode page tables and `page_charset2uni`.

**Conversion behavior:**
- `uni2char()` handles `0x20ac` specially as CP936 byte `0x80`.
- Unicode plane `0x00` falls back to ASCII passthrough when no table entry exists and `cl < 0x80`.
- Other Unicode pages are accepted only if `page_uni2charset[ch]` is non-`NULL` and the selected two-byte entry is nonzero.
- `char2uni()` treats a single byte as ASCII-like input, except `0x80` maps to Euro.
- For two or more input bytes, it attempts a two-byte table lookup using `page_charset2uni[ch]`; if unavailable or `cl == 0`, it falls back to consuming one byte.

**Risks/study notes:**
- The visible mapping tables are dense binary data in C form; correctness depends on exact byte order and table alignment. Small edits can silently corrupt conversions.
- `boundlen` checks are central: `uni2char()` requires two output bytes for table entries, while ASCII/Euro need one.
- Zero-pair entries mean invalid/unmapped Unicode values in `uni2char()`.
- In `char2uni()`, fallback to single-byte decoding can accept bytes that are not valid lead bytes.
- This file is ABI/tooling-relevant mostly through deterministic charset conversion behavior, module aliasing, and kernel NLS registration rather than through compiler logic.
