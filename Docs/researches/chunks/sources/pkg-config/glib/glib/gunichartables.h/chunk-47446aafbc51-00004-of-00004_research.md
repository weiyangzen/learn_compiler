## `sources/pkg-config/glib/glib/gunichartables.h`

This chunk is the data-heavy tail of GLib’s Unicode character table header. Its purpose is to provide compact, static lookup tables for Unicode character attributes and case conversion behavior, especially simple case mappings, titlecase mappings, special multi-codepoint mappings, and casefolding exceptions.

Important symbols and layout:
- `attr_data[][256]`: paged `gunichar` lookup blocks, one 256-codepoint page at a time. Entries are mostly direct mappings between lowercase/uppercase peers, with many `0x0000` slots for “no mapping/default”. Some tagged values such as `0x1000000`, `0x1000086`, etc. clearly indicate indirect/special handling rather than a plain Unicode scalar.
- `attr_table_part1[763]`: page index table for `U+0000` through `U+2FAFF`. Values either point into `attr_data` or use sentinel-style expressions like `0x0000 + G_UNICODE_MAX_TABLE_INDEX` to mark default/unmapped pages.
- `attr_table_part2[768]`: page table for `U+E0000` through `U+10FFFF`. In this visible chunk it is entirely sentinel/default entries.
- `title_table[][3]`: explicit titlecase triples of `{titlecase, uppercase, lowercase}` for cases that cannot be derived from a simple pair mapping, notably digraph/trigraph titlecases and Greek extended forms.
- `special_case_table[]`: UTF-8 encoded records for multi-character case mappings. The comment documents record structure: best single-character fallback plus lowercase/uppercase/titlecase expansions separated by `\0`.
- `casefold_table[]`: explicit casefold exceptions not derivable by normal lowercasing, e.g. `0x00DF -> "ss"`, Greek sigma handling, ligatures, Roman numerals, enclosed alphanumerics, and Armenian ligatures.

Dependencies and visible conventions:
- Uses GLib types/macros: `gunichar`, `gint16`, `gchar`, `guint16`, `G_UNICODE_MAX_TABLE_INDEX`, `G_UNICODE_PRIVATE_USE`.
- Depends on a consumer elsewhere in GLib understanding the tagged values in `attr_data`, the page-index indirection in `attr_table_part1/part2`, and the byte encoding format in `special_case_table`.
- The tables are tightly coupled: page tables select an `attr_data` page; special/tagged `attr_data` entries likely drive lookups into `title_table`, `special_case_table`, or related metadata.

Integration role:
- This header is effectively Unicode runtime data embedded in the library, enabling fast, allocation-free character classification/casing logic.
- The visible pages cover many scripts and ranges: Latin extended, Greek, Cyrillic, Armenian, Georgian, fullwidth Latin, Deseret, and others. That breadth indicates this is central infrastructure for `g_unichar_*` style APIs rather than feature-specific code.

Risks and maintenance concerns:
- The encoding is compact but opaque. Magic values such as `0x10000xx` and sentinel arithmetic require exact agreement with decoding code; accidental edits would be high-risk.
- Unicode correctness depends entirely on table generation quality. A stale or partially regenerated table would silently break casing/folding for specific scripts.
- `special_case_table` and `casefold_table` embed UTF-8 bytes manually; they are efficient but hard to audit by eye.
- Sparse page tables with sentinel reuse improve size, but mistakes in page indexing could corrupt large Unicode ranges at once.

Study notes:
- Read this as generated data, not hand-maintained logic.
- Start from the consumers of `attr_table_part1/part2` and `casefold_table` to understand the tagged entry format.
- Treat `title_table`, `special_case_table`, and `casefold_table` as the “exception path”; `attr_data` covers the fast path for simple one-to-one mappings.
- The repeated sentinel pages show a compression strategy: only pages with non-default casing data get materialized in `attr_data`.
