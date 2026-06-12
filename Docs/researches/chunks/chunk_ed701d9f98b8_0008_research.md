# Chunk Research: chunk_ed701d9f98b8_0008

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 34201-38729

## Scope

This chunk is a raw Unicode Character Database `UnicodeData.txt` slice covering 4,529 assigned-code-point records from `1D2E2;MAYAN NUMERAL TWO` through `1F7B8;HEAVY SIX SPOKED ASTERISK`. It spans the tail of Mayan numerals, Tai Xuan Jing symbols, counting rod and ideographic tally numerals, the Mathematical Alphanumeric Symbols block, Sutton SignWriting, several modern script blocks in Plane 1, Arabic mathematical alphabetic symbols, and a large part of emoji, pictographic, alchemical, and geometric symbol data.

The chunk is data, not executable source. Its operational surface is the semicolon-delimited UCD schema consumed by GCC Unicode update tools and libcpp/libstdc++ generators.

## Data API And Fields

Every visible row uses the 15-field `UnicodeData.txt` contract:

1. code point
2. character name
3. general category
4. canonical combining class
5. bidirectional class
6. decomposition mapping
7. decimal digit value
8. digit value
9. numeric value
10. mirrored flag
11. old Unicode 1.0 name
12. ISO comment
13. uppercase mapping
14. lowercase mapping
15. titlecase mapping

The chunk's general-category mix is: `So` 2302, `Lo` 594, `Ll` 562, `Lu` 478, `Mn` 203, `No` 191, `Nd` 100, `Lm` 72, `Sm` 12, `Po` 8, `Sk` 5, and `Sc` 2. Bidi classes present are `L` 2163, `ON` 1544, `R` 287, `AL` 270, `NSM` 203, `EN` 61, and `ET` 1.

Important field patterns in this range:

- Numeric values appear on 291 records, including Mayan numerals, counting rods, script-specific digits, Indic Siyaq, Ottoman Siyaq, and enclosed alphanumeric symbols. Decimal digit values appear on 100 `Nd` records; digit values appear on 111 records.
- Decomposition mappings appear on 1,335 records. Most are compatibility mappings: 1,137 `<font>`, 80 `<square>`, 47 `<compat>`, 39 `<super>`, 26 Cyrillic `<sub>`, and 6 `<circle>` mappings.
- Case mappings appear only for Adlam in this chunk: 34 uppercase, 34 lowercase, and 34 titlecase mappings. Mathematical alphanumeric letters have `<font>` decompositions but no simple case mappings.
- Combining marks appear as 203 `Mn` records. Most have combining class 0, but 76 have nonzero canonical combining class: 64 at `230`, 9 at `220`, 2 at `232`, and one Adlam nukta at `7`.
- There are no `First`/`Last` range marker rows inside this line range; all rows are explicit code points.

## Major Code-Point Bands

The visible records begin mid-subblock at Mayan numerals:

- `1D2E2..1D2F3`: Mayan numerals two through nineteen. Numeric values are populated, but zero and one are in the previous chunk.
- `1D300..1D356`: Tai Xuan Jing monogram, digrams, and tetragrams, all `So`.
- `1D360..1D378`: counting rod digits, ideographic tally marks, and tally marks, with numeric values.
- `1D400..1D7FF`: Mathematical Alphanumeric Symbols. These are mostly `Lu`, `Ll`, `Lm`, `Nd`, and `Sm`, with extensive `<font>` decompositions to ASCII, Greek, digits, or mathematical symbols.
- `1D800..1DAAF`: SignWriting symbols, mostly `So` with bidi `L`.
- `1DF00..1DF2A`: Latin Extended-G entries, including lowercase, uppercase, and modifier letters.
- `1E000..1E08F`: combining Glagolitic letters and Cyrillic modifier letters, including nonzero combining classes and `<super>`/`<sub>` compatibility mappings.
- `1E100..1E14F`: Nyiakeng Puachue Hmong letters, marks, digits, and signs.
- `1E290..1E2FF`: Toto and Wancho script rows.
- `1E4D0..1E4F9`: Nag Mundari letters, marks, and digits.
- `1E5D0..1E5FF`: Ol Onal letters, marks, digits, and punctuation.
- `1E6C0..1E6FF`: Tai Yo letters, marks, digits, and symbols.
- `1E7E0..1E7FE`: Ethiopic Extended-B syllables.
- `1E800..1E8D6`: Mende Kikakui syllables plus combining numeric marks.
- `1E900..1E95F`: Adlam right-to-left letters, marks, digits, and punctuation with simple case pairs.
- `1EC71..1ECB4`: Indic Siyaq numbers and number forms with bidi `AL`.
- `1ED01..1ED3D`: Ottoman Siyaq numbers with bidi `AL`.
- `1EE00..1EEF1`: Arabic Mathematical Alphabetic Symbols, mostly `Lo`/`Sm`, bidi `AL`, and `<font>` decompositions to Arabic letters.
- `1F000..1F0F5`: Mahjong, domino, and playing-card symbols.
- `1F100..1F1FF`: enclosed alphanumeric, parenthesized, squared, negative squared, and regional indicator symbols. This region carries many `<compat>`, `<circle>`, `<square>`, and numeric fields.
- `1F300..1F6FC`: most Miscellaneous Symbols and Pictographs plus Transport and Map Symbols, represented primarily as `So` and bidi `ON`.
- `1F700..1F773`: Alchemical Symbols.
- `1F780..1F7B8`: the start of Geometric Shapes Extended in this chunk, ending before the rest of the star/shape sequence.

## Control Flow

There is no runtime control flow inside the file. Consumers stream the file in code-point order and parse each line into UCD fields. The visible flow for this chunk is therefore data-driven:

- Generators that need character names consume fields 1 and 2 for direct name tables and generated-name handling.
- Identifier and normalization tools consume the combining class and decomposition mapping fields. In libcpp's `makeucnid.cc`, compatibility mappings beginning with `<...>` are skipped for canonical decomposition handling, while canonical combining class values are stored for normalization checks.
- Width and locale generation helpers read category, combining class, bidi, and decomposition information in conjunction with companion files such as `EastAsianWidth.txt`, `DerivedCoreProperties.txt`, and `HangulSyllableType.txt`.
- libstdc++ Unicode table generation primarily uses companion derived-property files, but this `contrib/unicode` directory is the shared update source for generated Unicode support data.

Because this chunk contains no range marker pairs, consumers that expand `<..., First>`/`<..., Last>` ranges do not exercise that path on these lines.

## State And Data Semantics

The only state is tabular Unicode metadata. Code-point order is significant for consumers that stream records, derive ranges, or assume monotonically increasing input. The chunk preserves increasing Plane 1 scalar values and contains no surrogate-category rows.

Compatibility decompositions are a dominant semantic feature. Mathematical alphanumeric and Arabic mathematical symbols decompose to base Latin, Greek, digit, mathematical, or Arabic code points under compatibility normalization, but they remain distinct assigned characters in the raw data. Enclosed and squared alphanumerics similarly map to compatibility sequences that can contain multiple scalar values, such as digit-plus-punctuation or Latin-letter sequences.

Adlam is the only visible case-mapped script. It uses right-to-left bidi class `R` for cased letters and supplies simple upper/lower/title mappings in fields 13-15. Other alphabetic blocks in this chunk are mostly uncased `Lo`, `Lm`, or styled mathematical letters with compatibility decompositions rather than case mappings.

Combining marks are distributed across Glagolitic, Cyrillic, Nyiakeng Puachue Hmong, Toto, Wancho, Nag Mundari, Ol Onal, Tai Yo, Mende Kikakui, and Adlam. Their categories, bidi `NSM`, and canonical combining classes directly affect normalization and display-order algorithms in downstream consumers.

Numeric state is varied. Some records are decimal digits with decimal and digit values, while many `No` records expose only numeric values. Parsers must preserve all three numeric fields separately rather than collapse them to one integer concept.

## Dependencies

This data depends on the Unicode Character Database schema and version represented by the surrounding `contrib/unicode` snapshot. Companion files in the same directory provide derived and behavioral properties not encoded here, including `DerivedCoreProperties.txt`, `DerivedGeneralCategory.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `HangulSyllableType.txt`, `PropList.txt`, `NameAliases.txt`, and `emoji-data.txt`.

Local GCC consumers visible in the tree include:

- `sources/gcc/libcpp/makeucnid.cc`, which reads `UnicodeData.txt` for combining classes and decompositions while building universal-character-name identifier tables.
- `sources/gcc/libcpp/makeuname2c.cc`, which reads `UnicodeData.txt` and `NameAliases.txt` to build Unicode name lookup support.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` and `from_glibc/utf8_gen.py`, which parse all 15 fields and expand range markers for locale and width generation.
- `sources/gcc/contrib/unicode/gen_wcwidth.py`, `gen-combining-chars.py`, `gen-printable-chars.py`, and `gen_libstdcxx_unicode_data.py`, which participate in generated Unicode tables, sometimes using Python's `unicodedata` or companion UCD files in addition to this text file.

External dependencies are Unicode UCD semantics from UAX #44 and correct synchronized versions of all companion data files.

## Risks And Edge Cases

The line range starts and ends in the middle of logical Unicode areas. Mayan numerals zero and one are immediately before the chunk, and the geometric shapes extended sequence continues after `1F7B8`. Any merged per-file research must avoid describing those subblocks as complete based only on this chunk.

Compatibility decompositions are dense and variable-length. Consumers with fixed decomposition buffers must distinguish canonical decompositions from compatibility mappings and handle multi-code-point compatibility sequences correctly. In this chunk, libcpp's canonical-decomposition path intentionally ignores mappings whose field starts with `<`.

The mathematical alphanumeric block can mislead code that assumes letters with `Lu`/`Ll` categories have simple case mappings. These styled letters are cased by category but do not populate fields 13-15 here; their relationship to ASCII and Greek base letters is through `<font>` compatibility decomposition.

Adlam combines right-to-left cased letters, nonspacing marks, decimal digits, and punctuation. Consumers that assume Plane 1 scripts are left-to-right, uncased, or mark-free would mishandle this block.

The numeric fields carry different meanings. Mayan, counting rod, Siyaq, enclosed, and script digits do not all populate decimal, digit, and numeric fields identically. Downstream code should not derive decimal-digit status solely from a non-empty numeric value.

The chunk contains names and compatibility decompositions for emoji and pictographic symbols, but emoji behavior is not fully described by `UnicodeData.txt`; it depends on `emoji-data.txt`, variation-selector data elsewhere in the UCD, and grapheme-break properties.

## Unresolved Cross-Chunk References

The previous chunk is needed for the beginning of the Mayan numeral sequence, especially `1D2E0` and `1D2E1`, and for the end of the preceding Kaktovik numeral block.

The following chunk is needed for the remainder of Geometric Shapes Extended after `1F7B8`, starting with `1F7B9`, and for all later Plane 1 symbols and subsequent Unicode planes represented later in `UnicodeData.txt`.

The file header, Unicode version context, licensing context, and any earlier examples of range-marker records are outside this chunk. This chunk also does not show consumers' generated output files, so final integration behavior must be reconciled with reports for the generator programs and companion UCD files.
