## `sources/pkg-config/glib/glib/gunidecomp.h`

This chunk is a generated Unicode decomposition data header used by GLib-style Unicode normalization code. It is a partial view: it starts mid-table, includes the full visible `decomp_expansion_string`, defines `decomposition_step`, and begins `decomp_step_table`.

Important visible symbols and data:

- `G_UNICODE_NOT_PRESENT_OFFSET` is used as a sentinel in decomposition table rows where one of two offset fields is absent.
- The leading visible table rows map Unicode scalar values to offsets in `decomp_expansion_string`; examples cover Arabic presentation forms, fullwidth ASCII/kana, mathematical alphanumeric symbols, Arabic mathematical alphabetic symbols, enclosed/circled forms, Japanese compatibility forms, and CJK compatibility ideographs.
- `static const gchar decomp_expansion_string[]` is a large NUL-separated UTF-8 string pool. Comments annotate byte offsets, and table rows point into this pool.
- `typedef struct { gunichar ch; gunichar a; gunichar b; } decomposition_step;` defines a compact binary decomposition record.
- `static const decomposition_step decomp_step_table[]` begins with canonical-looking two-codepoint decompositions such as `À -> A + U+0300`, `Á -> A + U+0301`, etc.

Dependencies are GLib Unicode scalar/string types: `gchar` and `gunichar`. The file also depends on the sentinel macro and likely on surrounding lookup code not visible in this chunk. The data itself is static const, so including this header in multiple C translation units could duplicate large read-only tables unless the surrounding project only includes it from one implementation file.

Integration role: this is not business logic; it is a generated lookup substrate for Unicode decomposition/normalization. The offset table and string blob work together: numeric offsets must exactly match byte positions in `decomp_expansion_string`. The `decomp_step_table` provides direct binary decomposition triples for code points that decompose into two Unicode scalars.

Risks and maintenance notes:

- Manual edits are high risk because every offset comment/table value must stay byte-accurate.
- The string pool stores UTF-8 bytes, not `gunichar` arrays; consumers must treat offsets as byte offsets into NUL-terminated UTF-8 substrings.
- Some decompositions expand to compatibility text like ASCII punctuation, units, fractions, kana sequences, Hangul jamo, Arabic ligatures, and CJK ideographs, so callers need to distinguish decomposition modes using the table fields/sentinel logic.
- The chunk ends mid-entry in `decomp_step_table`, so table length, sorting guarantees, lookup functions, and generation provenance are not visible here.
