# Chunk Research: chunk_0c8be009b43f_0002

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`  
Line range: 3381-6500

## Scope And Role

This chunk is a middle slice of the Unicode Character Database file `DerivedNormalizationProps-17.0.0.txt`, inside the `NFKC_Casefold (NFKC_CF)` derived property table. It is data only: there are no functions, classes, macros, or executable statements. Consumers parse each record as a code point or code point range, the property name `NFKC_CF`, a replacement mapping that may be empty, and a comment carrying general category/count/name metadata.

The visible table entries define NFKC casefold mappings for loose matching and identifier handling. The section header before this chunk states that `NFKC_CF` is built by repeatedly applying NFKC, case folding, and removal of default-ignorable code points to a stable result; omitted code points map to themselves. This chunk starts mid-table at Cyrillic capital letter mappings and ends mid-Arabic Presentation Forms-A ligature mappings.

## Data Shape And APIs

There is no callable API in this chunk. The stable data contract visible from the file is:

- Field 1: a source code point such as `042B`, or a range such as `115F..1160`.
- Field 2: the derived property label, always `NFKC_CF` in this chunk.
- Field 3: zero or more mapped code points. Empty mappings are intentional and remove default-ignorable characters from the folded output.
- Comment: Unicode general category, optional range count in brackets, and character/range names.

Within lines 3381-6500 there are 3,120 data records, including 85 range records. Of those records, 1,090 map to multiple code points and 12 have an empty mapping. The chunk is therefore not just simple lowercase conversion: it also includes compatibility decompositions, presentation-form decompositions, symbol expansions, spacing/format removals, and script-specific canonicalized forms.

Major visible mapping groups include:

- Cyrillic and Armenian casefold mappings from capital letters to small letters, plus Armenian small ligature `0587` to `0565 0582`.
- Arabic, Indic, Thai, Lao, Tibetan, Georgian, Cherokee, Khmer, Mongolian, and Hangul normalization/folding records.
- Latin, Greek, Cyrillic, Georgian, and Cherokee extended casefold records, including modifier letters and compatibility letters.
- Default-ignorable or format-control removals such as `061C`, `115F..1160`, `17B4..17B5`, `180B..180F`, `200B..200F`, `202A..202E`, `2060..206F`, and `3164`.
- Whitespace, punctuation, symbol, fraction, numeral, enclosure, CJK radical, Kangxi radical, kana, Hangul compatibility, CJK compatibility ideograph, Latin ligature, Armenian presentation, and Arabic presentation-form compatibility mappings.
- Arabic Presentation Forms-A mappings from `FB00` through the chunk end at `FDA7`, with many records decomposing shaped Arabic letters and ligatures to base Arabic sequences.

## Control Flow

There is no runtime control flow. Effective behavior is determined by parser logic outside this file:

1. Read records in source order.
2. Ignore comments except for metadata validation or diagnostics.
3. Apply the `NFKC_CF` mapping to listed code points/ranges.
4. For missing code points, use the section-level default mapping to the same code point.
5. For strings, apply NFC after per-character mapping, because adjacent characters can interact after decomposition and folding.

Chunk-local ordering is significant for table-generation consumers because ranges and singletons are presented in ascending code point order. This chunk begins immediately after the previous Cyrillic entry `042A` and ends immediately before the next Arabic ligature entry `FDA8`, so the surrounding chunks are needed for a complete contiguous table.

## State And Invariants

The only state represented here is immutable Unicode data. Important invariants visible in this chunk:

- Every data line uses the `NFKC_CF` property.
- Mappings may be empty, one code point, or multiple code points.
- Ranges may map every source code point in the range to the same target sequence, as with many Arabic presentation-form ranges and default-ignorable ranges.
- Empty mappings encode removal, not parse failure.
- Comments include useful but non-authoritative metadata; parsers should treat the semicolon-separated fields as the data source.
- Omitted code points outside the explicit records are unchanged by the property-level `@missing` rule.

General-category metadata in this slice spans letters (`L&`, `Lo`, `Lm`), marks (`Mn`), numbers (`No`, `Nl`), separators (`Zs`), controls/formats (`Cf`, one `Cn` reserved entry), punctuation, symbols, and currency. A consumer that assumes only letters or only one-to-one case mappings would lose required normalization behavior.

## Dependencies

This chunk depends on Unicode Standard Annex #44 / UCD parsing conventions described in the file header. It also depends on the `NFKC_CF` section header before line 3381 for the property semantics, missing-value rule, and warning about applying NFC to strings after mapping.

Likely repository consumers are Unicode table generators or compiler front-end identifier logic that ingest GCC's vendored Unicode data. Such consumers must handle:

- Hexadecimal code point parsing.
- Inclusive ranges with `..`.
- Empty mapping fields.
- Variable-length mapping sequences.
- Comments that sometimes omit extra spacing, such as later Arabic ligature records in adjacent lines using `#Lo`.
- Unicode version coupling: this file is for Unicode 17.0.0 and should stay consistent with the other UCD files in `sources/gcc/contrib/unicode`.

## Risks And Edge Cases

- The chunk starts and ends mid-section. A standalone parser test using only this chunk would miss the `NFKC_CF` header and the `@missing` rule.
- Empty mappings are easy to mishandle as malformed rows. In this slice they deliberately remove default-ignorable code points and format controls.
- Multi-code-point mappings require output buffers or generated tables that can represent sequences, not just scalar replacement values.
- Several mappings expand to sequences containing spaces, combining marks, Arabic marks, or multiple ideographs. String-level NFC recomposition after mapping is required by the section note.
- Range records with a shared mapping must not be misread as one source code point. Examples include Hangul fillers, Unicode spaces, bidi format controls, Arabic presentation-form ranges, and CJK compatibility ideograph ranges.
- The `2065` reserved entry has category `Cn` and an empty mapping. Consumers should not reject it solely because it is reserved in the comment metadata.
- Arabic presentation-form decompositions dominate the end of the chunk. Incorrect handling can affect identifier/security-sensitive loose matching in Arabic-script text.
- Manual edits are high risk because this file is generated Unicode data; consistency depends on the Unicode version and companion data files.

## Unresolved Cross-Chunk References

- Lines before 3381 contain the start of the `NFKC_CF` section, the `@missing` rule, and the beginning of Latin/Greek/Cyrillic mappings. They are required to reconstruct complete section semantics and the first part of the ordered table.
- Line 3381 starts at `042B`; the immediately preceding Cyrillic capital mapping `042A ; NFKC_CF; 044A` is outside this chunk.
- Line 6500 ends at `FDA7`; Arabic ligature mappings continue at `FDA8` and later through additional Arabic Presentation Forms, variation selectors, vertical/small forms, and other compatibility records outside this chunk.
- Whole-file behavior also depends on earlier derived normalization properties and later `NFKC_CF` records, plus any GCC generator/parser code that consumes this text file.
