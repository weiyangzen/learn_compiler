## `sources/pkg-config/glib/glib/gunidecomp.h`

This generated header provides Unicode normalization lookup data for GLib. The visible chunk defines constants, compact page-indexed canonical combining class tables, and the beginning of a decomposition lookup table used to map Unicode code points to canonical and compatibility decomposition sequences.

Important symbols and configuration:
- Include guard is `DECOMP_H`; the file says it is automatically generated and should not be edited manually.
- `G_UNICODE_LAST_CHAR` is `0x10ffff`, matching the Unicode scalar range ceiling.
- `G_UNICODE_MAX_TABLE_INDEX` is `(0x110000 / 256)`, used as a sentinel-style offset for page-table entries that have no data.
- `G_UNICODE_LAST_CHAR_PART1` is `0x2FAFF`; `G_UNICODE_LAST_PAGE_PART1` is `762`, splitting the Unicode space into table parts.
- `G_UNICODE_NOT_PRESENT_OFFSET` is `65535`, used in decomposition entries where canonical or compatibility decomposition is absent.
- `cclass_data[][256]` stores combining class values by sparse Unicode page. Visible pages include low combining-mark pages such as 3-32, selected later pages such as 166-278, and pages 465-466.
- `combining_class_table_part1[763]` maps Unicode page numbers up to page 762 to either an index into `cclass_data` or the sentinel `G_UNICODE_MAX_TABLE_INDEX`.
- `combining_class_table_part2[768]` begins a second page-index table; in this visible chunk it is mostly sentinel values.
- `typedef struct decomposition { gunichar ch; guint16 canon_offset; guint16 compat_offset; }` defines decomposition index records.
- `decomp_table[]` is sorted by Unicode code point in the visible region. Each row maps `ch` to offsets into an unavailable decomposition-sequence pool, with `G_UNICODE_NOT_PRESENT_OFFSET` marking missing canonical or compatibility data.

Dependencies:
- Requires GLib integer and Unicode typedefs: `guchar`, `gint16`, `gunichar`, and `guint16`.
- Depends on other generated normalization data not visible in this chunk, especially the decomposition sequence storage referenced by offsets such as `49`, `5165`, `14573`, etc.
- The data is tied to a particular Unicode database generation; the chunk itself does not expose the generator or Unicode version.

Integration role:
- This is not algorithmic code but ABI-relevant static data compiled into GLib Unicode normalization support.
- Consumers likely perform page-based lookup: compute page/code-point low byte, resolve the page through `combining_class_table_part1` or part 2, then index `cclass_data`.
- Decomposition lookup likely uses `decomp_table` with binary search or generated range lookup, then chooses `canon_offset` or `compat_offset` depending on normalization form.

Risks:
- Manual edits would easily corrupt Unicode normalization behavior; offsets and table indices must stay synchronized with the generated decomposition string pool.
- `gint16` table entries intentionally store sentinel-like values derived from `G_UNICODE_MAX_TABLE_INDEX`; code using them must distinguish table indexes from missing-page markers correctly.
- `guint16` offsets cap representable decomposition data at `65535`; `65535` is reserved as “not present,” so generator output must avoid valid offsets colliding with that sentinel.
- The visible chunk is partial and ends mid-entry around `0xfe6...`, so completeness, final array sizes, and closing declarations cannot be verified from this prompt.

Study notes:
- Treat numeric combining classes such as `230`, `220`, `216`, `1`, `7`, and `9` as Unicode Canonical Combining Class values, not arbitrary flags.
- Compatibility-only entries include many formatting, superscript/subscript, circled, CJK compatibility, Arabic presentation, and unit-symbol code points.
- Canonical entries dominate Latin accented letters, Greek, Cyrillic, Indic, Tibetan, Japanese voiced kana, and CJK compatibility ideographs.
- Repeated offsets indicate shared decomposition sequences; changing one sequence pool entry would affect multiple code points.
