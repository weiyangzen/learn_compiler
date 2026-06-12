# Chunk Research: chunk_fccf9eefd2c2_0005

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`
Line range: 12533-13601

## Scope

This chunk is the final line range of `DerivedCoreProperties.txt`. It starts mid-section inside `Derived Property: Grapheme_Base`, continues through the deprecated `Grapheme_Link` section and the `Indic_Conjunct_Break` data, and ends at `# EOF`.

The file is a generated Unicode Character Database text artifact, not executable source. Its effective APIs are its semicolon-delimited property records, section headers, `@missing` comments, and total-count comments consumed by GCC Unicode update scripts or any parser that reads UCD-style property data.

## Data APIs And Records

- Lines 12533-12988 close the `Grapheme_Base` derived property. Records use the format `codepoint-or-range ; Grapheme_Base # general-category [count] name-range`.
- The chunk begins at `111E1..111F4 ; Grapheme_Base`, so earlier `Grapheme_Base` entries and the section header are outside this chunk.
- The covered `Grapheme_Base` entries include many supplementary-plane scripts and symbols, including Khojki, Multani, Grantha, Tulu-Tigalari, Newa, Tirhuta, Siddham, Modi, Takri, Ahom, Dogra, Warang Citi, Dives Akuru, Nandinagari, Zanabazar Square, Soyombo, Sunuwar, Bhaiksuki, Marchen, Masaram Gondi, Gunjala Gondi, Tolong Siki, Makasar, Kawi, Cuneiform, Egyptian and Anatolian hieroglyphs, Tangut, Nushu, Duployan, musical symbols, mathematical alphanumerics, emoji and pictographs, and CJK extension ranges.
- Line 12988 declares `# Total code points: 157494` for the whole `Grapheme_Base` property, including the earlier part of the section outside this chunk.
- Lines 12992-13061 define `Derived Property: Grapheme_Link (deprecated)`, generated from canonical combining class `Virama`, and explicitly instruct consumers to use `Canonical_Combining_Class=Virama` directly instead.
- Lines 13065-13600 define `Derived Property: Indic_Conjunct_Break`. Records use a multi-field property spelling such as `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend`.
- Lines 13070-13073 define the default API contract for omitted `Indic_Conjunct_Break` code points: all code points not explicitly listed have `None`, with `# @missing: 0000..10FFFF; InCB; None`.
- Lines 13077-13100 list `Indic_Conjunct_Break=Linker`, totaling 20 code points.
- Lines 13104-13183 list `Indic_Conjunct_Break=Consonant`, totaling 911 code points.
- Lines 13187-13599 list `Indic_Conjunct_Break=Extend`, totaling 2217 code points.
- Line 13601 is the file terminator comment `# EOF`.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in how a UCD parser traverses the text:

1. Maintain the active section from comment headers.
2. Parse non-comment, non-blank records into code point ranges and property/value fields.
3. Treat `Grapheme_Base` records as a binary derived-core property.
4. Treat `Grapheme_Link` as a deprecated binary property, if the consumer still supports it.
5. Treat `InCB; <value>` records as `Indic_Conjunct_Break` enumerated values, not as simple binary properties.
6. Apply the `@missing` line for `Indic_Conjunct_Break` so unlisted code points resolve to `None`.
7. Use total-count comments as validation metadata rather than as records.

The major intra-chunk transition is at lines 12990-13077: `Grapheme_Base` ends, deprecated `Grapheme_Link` appears, and then `Indic_Conjunct_Break` starts with explanatory generation comments and an `@missing` default.

## State And Invariants

- State is entirely declarative: each row contributes a code point or range to a property set or property value.
- Ranges are sorted by code point within each section in the visible chunk.
- Comments after `#` carry general category, count, and Unicode character names; they should not be treated as authoritative property fields by machine parsers.
- The chunk uses hexadecimal scalar values up through supplementary planes and private tag/variation-selector ranges.
- `Grapheme_Base` in this chunk contains broad base-character categories including letters, spacing marks, numbers, punctuation, symbols, currency symbols, math symbols, and emoji modifiers.
- `Grapheme_Link` overlaps conceptually with several virama/linker characters that later also appear in `InCB; Linker`.
- `InCB; Extend` includes many combining marks and format/modifier characters, including `ZERO WIDTH JOINER`, variation selectors, emoji modifiers, tag characters, and many script-specific vowel signs or combining marks.
- Section totals are whole-section validation state, not chunk-local totals.

## Dependencies

- The data depends on Unicode Character Database generation rules for `DerivedCoreProperties.txt`.
- `Grapheme_Base` depends on Unicode grapheme-cluster property derivation rules from earlier UCD source files.
- `Grapheme_Link` depends on `Canonical_Combining_Class=Virama`, and the file itself marks the property deprecated.
- `Indic_Conjunct_Break` is generated from `Grapheme_Cluster_Break`, `Indic_Syllabic_Category`, `Canonical_Combining_Class`, and `Script` properties as described by UAX #44.
- Downstream GCC consumers likely depend on exact UCD text syntax: code range, semicolon, property/value fields, optional comment, blank lines, and section separator comments.

## Risks

- A parser that assumes one semicolon-delimited property field will mishandle `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend`.
- A parser that treats every visible entry as `Grapheme_Base` will incorrectly include deprecated `Grapheme_Link` and `Indic_Conjunct_Break` rows after line 12988.
- A parser that ignores `@missing` may fail to assign `InCB=None` to unlisted code points.
- Chunk-local validation can be misleading because the totals at lines 12988, 13100, 13183, and 13599 describe whole sections or subsections, not only this chunk.
- The chunk begins in the middle of `Grapheme_Base`, so any consumer or merge step must preserve prior chunk entries and the original section header.
- The deprecated `Grapheme_Link` section may still be required for compatibility with older generated tables; deleting it solely because the comments recommend another source would be a behavioral change.
- Comments include character names such as emoji and symbols that may change across Unicode releases; downstream logic should rely on code point ranges and property fields, not names.
- Several code points appear in different properties in this same chunk, for example emoji modifiers are both `Grapheme_Base` and later `InCB; Extend`; consumers must keep properties independent.

## Unresolved Cross-Chunk References

- The `Grapheme_Base` section header and early entries are in an earlier chunk, so this report cannot verify the complete `Grapheme_Base` derivation or total of 157494 code points.
- Earlier chunks contain the preceding `Grapheme_Extend` and other derived-core properties that may interact with grapheme clustering in downstream GCC tables.
- The file prologue, Unicode version, copyright/license text, and generation metadata are outside this chunk.
- Any GCC scripts or generated headers that consume this data are outside this source-file chunk and must be researched separately to confirm exact parser behavior.
- The merge step must combine this tail chunk with earlier chunks before producing the final per-file report, especially because this chunk starts mid-property and ends at file EOF.
