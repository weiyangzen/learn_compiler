# Research: sources/gcc/contrib/unicode/UnicodeData.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5d06ef365510_0001: lines 1-4569
- chunk_c9cd19de7147_0002: lines 4570-9198
- chunk_517db5f97744_0003: lines 9199-14215
- chunk_c65ec0149565_0004: lines 14216-18602
- chunk_b74e52dc01b0_0005: lines 18603-23855
- chunk_466aba5c535b_0006: lines 23856-29094
- chunk_3f9aaa9941f4_0007: lines 29095-34200
- chunk_ed701d9f98b8_0008: lines 34201-38729
- chunk_f06c9441e88b_0009: lines 38730-40575

## Synthesized Findings

### chunk_5d06ef365510_0001 lines 1-4569

# Chunk Research: chunk_5d06ef365510_0001

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 1-4569

## Scope

This chunk covers the first 4,569 records of `UnicodeData.txt`, from `0000;<control>` through `1410;CANADIAN SYLLABICS WII`. The visible code point span is `U+0000` to `U+1410`, with gaps where Unicode has no assigned scalar values in this file. The chunk includes Basic Latin, Latin-1 Supplement, Latin Extended blocks, IPA/spacing modifier/combining marks, Greek, Cyrillic, Armenian, Hebrew, Arabic-family blocks, several Indic scripts, Thai/Lao/Tibetan/Myanmar/Georgian/Hangul Jamo, Ethiopic, Cherokee, and the start of Unified Canadian Aboriginal Syllabics.

`UnicodeData.txt` is not executable source. It is a semicolon-delimited Unicode Character Database input consumed by local table generators under `sources/gcc/contrib/unicode/` and `sources/gcc/libcpp/`.

## Record Format and Data Surface

Each visible line follows the standard 15-field UnicodeData layout:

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
11. Unicode 1.0 name
12. ISO comment
13. uppercase mapping
14. lowercase mapping
15. titlecase mapping

Observed in this chunk:

- 4,569 total records.
- No `, First>` / `, Last>` range markers appear in lines 1-4569.
- General categories include control (`Cc`), format (`Cf`), letters (`Lu`, `Ll`, `Lt`, `Lm`, `Lo`), marks (`Mn`, `Mc`, `Me`), numbers (`Nd`, `No`), punctuation, symbols, and separators.
- The largest categories in this slice are `Lo` with 1,894 records, `Ll` with 622, `Mn` with 616, and `Lu` with 594.
- Bidirectional classes include `L`, `R`, `AL`, `AN`, `NSM`, `BN`, `EN`, `ON`, and separator classes. This matters for consumers that use field 5 directly or keep it in parsed attribute state.
- 482 records contain decomposition mappings.
- 190 records carry decimal digit values, 202 carry digit values, and 264 carry numeric values.
- 549 records have lowercase mappings and 595 have titlecase mappings. No records in this slice have an uppercase mapping field populated in field 13, because lowercase/titlecase records point back to uppercase, while uppercase records point forward through field 14.

## APIs and Consumers

The data in this chunk is consumed by the repository's Unicode generation tooling rather than directly exposing functions.

- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` parses every line into `UNICODE_ATTRIBUTES`. Its `fill_attribute` function maps all 15 fields into named attributes such as `category`, `combining`, `bidi`, `decomposition`, `numeric`, `upper`, `lower`, and `title`.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` reads `UnicodeData.txt` lines to generate glibc-style UTF-8 charmap and width data. For this chunk, the important visible behavior is:
  - control characters named `<control>` may use the old Unicode 1.0 name from field 11 in charmap output;
  - `Mn` and `Me` records, and records whose bidi field is `NSM`, become zero-width candidates in `process_width`;
  - no range expansion path is triggered by this chunk because there are no `First`/`Last` records.
- `sources/gcc/libcpp/makeucnid.cc` reads `UnicodeData.txt` for identifier-related normalization tables. From each line it extracts the code point, canonical combining class, and canonical decomposition mapping. It ignores compatibility decompositions that begin with `<...>`.
- `sources/gcc/libcpp/makeuname2c.cc` reads names from `UnicodeData.txt` to produce name-to-code-point mappings, with special handling for generated ranges elsewhere in the full file and supplemental aliases from `NameAliases.txt`.
- `sources/gcc/contrib/unicode/README` describes this file as one of the authoritative Unicode input files for regenerating `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`.

## Control Flow Implied by This Chunk

For parser/generator control flow, this slice is straightforward line-by-line data:

- The file readers iterate from line 1 onward, parse the hexadecimal code point before the first semicolon, and then skip or consume fields by delimiter position.
- Since there are no range sentinels in this chunk, range state such as `fields_start` in `unicode_utils.py` and `utf8_gen.py` should remain empty after each normal record.
- Surrogate-specific branches do not apply here; this chunk ends before the UTF-16 surrogate area.
- `makeucnid.cc` will store nonzero canonical combining classes for many mark records, especially combining marks and script viramas. Those values later drive normalization and canonical ordering checks.
- `makeucnid.cc` will skip compatibility decompositions such as `<noBreak> 0020`, `<compat> ...`, `<super> ...`, and similar tagged decompositions, but will retain canonical decompositions such as Greek, Indic, Tamil, Hebrew, Tibetan, and other decomposed letter/sign forms.
- `utf8_gen.py` will treat `U+0000`-`U+001F` and `U+007F`-`U+009F` as named control entries, using old-name fallback where field 11 is present.

## State Encoded in the Chunk

The chunk contributes several kinds of generated-table state:

- Character identity: names for all assigned records from `U+0000` through `U+1410`, including old Unicode 1.0 names for many control or renamed characters.
- Classification state: general categories used by identifier, width, and name generation logic.
- Combining state: canonical combining classes, including many `230`, `220`, `9`, and script-specific values for combining marks and viramas.
- Bidirectional state: left-to-right, right-to-left, Arabic-letter, Arabic-number, nonspacing-mark, boundary-neutral, and other bidi classes.
- Numeric state: ASCII, Arabic-Indic, extended Arabic-Indic, NKo, Devanagari, Bengali, Gurmukhi, Gujarati, Oriya, Tamil, Telugu, Kannada, Malayalam, Thai, Lao, Tibetan, Myanmar, Ethiopic, and other number records visible in this slice.
- Case-mapping state: Latin, Greek, Cyrillic, Armenian, Georgian-related, Cherokee, and other case pairs. Some mappings point outside this chunk, especially Cherokee uppercase records that map to lowercase code points in later Unicode ranges such as `AB70`-`ABBF`.
- Width state: many `Mn`/`Me` marks and `NSM` bidi records are zero-width candidates for generated wcwidth tables; most other records default to width 1 unless overridden by external width data.

## Dependencies

This chunk's interpretation depends on:

- The UnicodeData 15-field schema. Field order is semantically significant; local consumers do positional parsing.
- `DerivedCoreProperties.txt`, used with this file for identifier and default-ignorable processing.
- `DerivedNormalizationProps.txt`, used with canonical decomposition and combining class data in normalization-related identifier tables.
- `EastAsianWidth.txt`, used with this file for width generation.
- `HangulSyllableType.txt`, used by width generation for Hangul jamo behavior.
- `NameAliases.txt`, used by `makeuname2c.cc` and potentially relevant to control entries whose primary name is `<control>`.
- `ucnid.tab`, which constrains which code points and decompositions are considered useful for supported language versions in `makeucnid.cc`.

## Risks and Edge Cases

- The file is positional data. Any added, removed, or extra semicolon in this chunk would shift fields and break local parsers or silently corrupt generated tables.
- `makeucnid.cc` uses a fixed decomposition buffer of four code points and fails when more than two decomposition code points are parsed for canonical decompositions. This chunk contains many decompositions but visible canonical decompositions are short enough for that logic; compatibility decompositions are skipped.
- Compatibility decompositions are intentionally ignored by `makeucnid.cc`. Consumers expecting NFKC-like behavior must account for external logic rather than assuming all decomposition field contents are used.
- `<control>` records rely on old-name fallback in `utf8_gen.py`. Entries without a usable old name may need `NameAliases.txt` to produce human-friendly aliases in other contexts.
- The chunk contains many nonspacing marks whose width and normalization behavior is sensitive to field 3, field 4, and field 5. Misclassifying `Mn`, `Me`, or `NSM` records would affect generated wcwidth and identifier normalization tables.
- Several visible case mappings point outside the line range. A chunk-local analysis cannot validate those targets without later chunks.
- The chunk ends in the middle of the Canadian Syllabics block. Any per-block conclusions for that script are incomplete until subsequent lines are inspected.

## Unresolved Cross-Chunk References

- Cherokee uppercase records around `U+13A0`-`U+13EF` include lowercase mappings to `U+AB70`-`U+ABBF`, outside this chunk.
- This chunk begins the Canadian Syllabics block at `U+1400` and stops at `U+1410`; the rest of that block is in a later chunk.
- Full validation of Unicode generated ranges is outside this chunk because range markers such as CJK, Hangul syllables, private-use, and surrogate ranges appear later in the file.
- Full name alias behavior cannot be resolved from this file slice alone because aliases are stored in `NameAliases.txt`.
- Width results cannot be determined solely from this chunk because full wcwidth generation also depends on `EastAsianWidth.txt`, `DerivedCoreProperties.txt`, and `HangulSyllableType.txt`.
- Identifier eligibility cannot be determined solely from this chunk because `makeucnid.cc` combines this data with `ucnid.tab`, `DerivedNormalizationProps.txt`, and `DerivedCoreProperties.txt`.


### chunk_c9cd19de7147_0002 lines 4570-9198

# Chunk Research: chunk_c9cd19de7147_0002

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 4570-9198

## Scope Summary

This chunk is a data-only slice of the Unicode Character Database `UnicodeData.txt` file vendored under GCC's `contrib/unicode` directory. It contains 4,629 semicolon-delimited character records, from U+1411 `CANADIAN SYLLABICS WEST-CREE WII` through U+2761 `CURVED STEM PARAGRAPH SIGN ORNAMENT`.

The range begins in the middle of the Unified Canadian Aboriginal Syllabics block and ends in the middle of the Dingbats block. It contains no executable source code, but it is an input API for GCC Unicode table generators. Consumers depend on the exact 15-field UCD record shape:

1. code point
2. character name
3. general category
4. canonical combining class
5. bidi class
6. decomposition mapping
7. decimal digit value
8. digit value
9. numeric value
10. mirrored flag
11. Unicode 1.0 name
12. ISO comment
13. uppercase mapping
14. lowercase mapping
15. titlecase mapping

## Data Coverage

Visible block coverage includes:

- U+1411-U+167F, tail of Unified Canadian Aboriginal Syllabics.
- U+1680-U+169C, Ogham.
- U+16A0-U+16F8, Runic.
- U+1700-U+1773, Tagalog, Hanunoo, Buhid, and Tagbanwa.
- U+1780-U+17F9, Khmer and Khmer numeric symbols.
- U+1800-U+18AA, Mongolian.
- U+18B0-U+18F5, Unified Canadian Aboriginal Syllabics Extended.
- U+1900-U+1A1B, Limbu, Tai Le, New Tai Lue, Khmer Symbols, and Buginese.
- U+1A20-U+1AAD, Tai Tham.
- U+1AB0-U+1AEB, Combining Diacritical Marks Extended.
- U+1B00-U+1CFA, Balinese, Sundanese, Batak, Lepcha, Ol Chiki, Cyrillic Extended-C, Georgian Extended, Sundanese Supplement, and Vedic Extensions.
- U+1D00-U+1FFE, Phonetic Extensions, Phonetic Extensions Supplement, Combining Diacritical Marks Supplement, Latin Extended Additional, and Greek Extended.
- U+2000-U+2064 and U+2066-U+209C, General Punctuation plus Superscripts and Subscripts.
- U+20A0-U+20F0, Currency Symbols and Combining Diacritical Marks for Symbols.
- U+2100-U+218B, Letterlike Symbols and Number Forms.
- U+2190-U+2429, Arrows, Mathematical Operators, Miscellaneous Technical, and Control Pictures.
- U+2440-U+2761, Optical Character Recognition, Enclosed Alphanumerics, Box Drawing, Block Elements, Geometric Shapes, Miscellaneous Symbols, and the start of Dingbats.

The category mix in this range is broad: letters (`Lo`, `Lu`, `Ll`, `Lt`, `Lm`), marks (`Mn`, `Mc`, `Me`), numbers (`Nd`, `Nl`, `No`), symbols (`So`, `Sm`, `Sc`, `Sk`), punctuation (`Po`, `Ps`, `Pe`, `Pi`, `Pf`, `Pd`, `Pc`), separators (`Zs`, `Zl`, `Zp`), and bidirectional format controls (`Cf`).

## APIs And Consumers

The file itself exposes no C/C++ symbols. Its API is the stable UCD text format consumed by local generator programs and scripts:

- `sources/gcc/libcpp/makeucnid.cc` reads `UnicodeData.txt` to populate canonical combining classes and canonical decomposition tables used when generating `libcpp/ucnid.h`.
- `sources/gcc/libcpp/makeuname2c.cc` reads names from `UnicodeData.txt` to generate the name-to-code-point lookup table in `libcpp/uname2c.h`.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` loads all 15 fields into `UNICODE_ATTRIBUTES`, expanding `First`/`Last` range pairs and ignoring surrogate code points.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` processes `UnicodeData.txt` rows to write glibc-style UTF-8 charmap data used by GCC's `gen_wcwidth.py` pipeline.
- `sources/gcc/contrib/unicode/README` documents the reproducible update flow: regenerate `generated_cpp_wcwidth.h`, `ucnid.h`, and `uname2c.h` from Unicode data files after updating the vendored inputs.

Within this chunk, `makeucnid.cc` is sensitive to canonical combining class and decomposition fields, while `makeuname2c.cc` is most sensitive to the code point and character name fields.

## Control Flow

There is no runtime control flow in this text file. Effective control flow is in parsers that scan each line:

- `makeucnid.cc::read_table` parses the code point, skips name and category, reads canonical combining class, skips bidi, then reads the decomposition field.
- Compatibility decompositions beginning with `<...>` are ignored by `makeucnid.cc`; canonical decompositions without a tag can be stored in `all_decomp` and sometimes in `decomp` when identifier validity flags allow it.
- `makeuname2c.cc::read_table` parses code point and name, skips generated range placeholder names, and inserts ordinary names into a compressed radix-tree representation.
- `unicode_utils.py::fill_attributes` requires exactly 15 fields per row and records every field by name. It has special handling for range markers ending in `, First>` and `, Last>`, though this chunk is mostly explicit individual records.
- `utf8_gen.py::process_charmap` writes each parsed row into UTF-8 charmap form and substitutes the Unicode 1.0 name for `<control>` names when available. This chunk has no control rows, but it does have many Unicode 1.0 legacy names in field 11.

## State And Data Semantics

This chunk contributes immutable source data. Generator state derived from it includes:

- Combining class values for marks in Indic-derived scripts, Balinese, Tai Tham, Vedic Extensions, Greek Extended, combining diacritical mark blocks, and symbol-combining marks.
- Canonical decompositions, notably Balinese composite letters/vowel signs near U+1B06 and extensive Latin Extended Additional and Greek Extended precomposed characters.
- Compatibility decompositions for modifier, superscript/subscript, letterlike, enclosed, and number-form symbols; these are relevant for consumers that preserve all UCD attributes, but `makeucnid.cc` deliberately skips tagged compatibility mappings.
- Decimal and numeric values for Khmer, Mongolian, Limbu, New Tai Lue, Tai Tham, Balinese, Sundanese, Lepcha, Ol Chiki, superscript/subscript digits, Roman numerals, fractions, and enclosed numbers.
- Case mappings for Latin Extended Additional, Greek Extended, Georgian Extended capitals, and selected letterlike symbols.
- Bidi classes including mostly `L`, `ON`, `NSM`, `EN`, `ET`, and whitespace/control classes, plus isolate and embedding controls in the General Punctuation region.

The data is order-sensitive for range and table generation: downstream tools assume monotonically increasing code points and a semicolon-delimited record per code point or range marker.

## Dependencies

This chunk depends on Unicode Consortium UCD format and on consistency with the other files in `sources/gcc/contrib/unicode`:

- `DerivedCoreProperties.txt` and `DerivedNormalizationProps.txt` combine with `UnicodeData.txt` in `makeucnid` to determine valid universal character names and normalization safety.
- `NameAliases.txt` combines with `UnicodeData.txt` in `makeuname2c` to support named universal character escapes.
- `EastAsianWidth.txt`, `PropList.txt`, and `HangulSyllableType.txt` participate in the `gen_wcwidth.py`/glibc-derived width pipeline.
- `DerivedGeneralCategory.txt`, `GraphemeBreakProperty.txt`, and `emoji-data.txt` are used by libstdc++ Unicode-data generation, and should match the same Unicode version even when this chunk is not directly read by that generator.

The README says the vendored files correspond to a Unicode versioned update workflow and currently describes Unicode 17.0.0 for regeneration.

## Risks And Edge Cases

- The line range starts after the beginning of the Canadian Syllabics block and ends before the end of Dingbats, so block-level conclusions require adjacent chunks.
- A malformed row with fewer or more than 15 fields would be rejected by `unicode_utils.py` and could misparse in the C++ generators, which use fixed delimiter walks rather than a structured CSV parser.
- `makeucnid.cc` stores at most two canonical decomposition code points and fails if a canonical decomposition is longer; this chunk contains many decompositions, so preserving canonical-vs-compatibility tags matters.
- Compatibility decomposition tags such as `<super>`, `<sub>`, `<circle>`, `<font>`, and `<fraction>` are semantically important. Removing the tag would make `makeucnid.cc` treat the mapping as canonical.
- Unicode names are used as keys for named character lookup. Renaming, changing aliases, or mishandling generated-name placeholders can create duplicate-name failures or broken named universal character escapes.
- Numeric fields are sparse but semantically loaded. Consumers that distinguish decimal digit, digit, and numeric values must not collapse fields 7-9.
- Several bidirectional format controls occur in the General Punctuation region. Treating `Cf` records as printable symbols would affect width, display, or identifier logic.
- Old Unicode 1.0 names appear for many symbols and punctuation records. They are separate from normative character names and should not be confused with aliases from `NameAliases.txt`.

## Unresolved Cross-Chunk References

- Lines before 4570 contain the start of Unified Canadian Aboriginal Syllabics and all earlier scripts/symbols needed for whole-file ordering and global category statistics.
- Lines after 9198 continue Dingbats from U+2762 onward and include later Unicode blocks needed for complete name, width, and identifier generation.
- Full normalization behavior depends on decompositions and combining classes outside this chunk, especially decomposed targets referenced by records in this chunk.
- Whole-file regeneration behavior requires the companion UCD files listed in the README; this chunk alone cannot validate Unicode version consistency.
- `makeuname2c.cc` generated-range handling is mostly for Hangul, CJK, and other large named ranges outside this chunk, but whole-file duplicate-name checks still span all chunks.


### chunk_517db5f97744_0003 lines 9199-14215

# Chunk Research: chunk_517db5f97744_0003

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 9199-14215

## Scope

This chunk is a 5,017-line slice of the semicolon-delimited Unicode Character Database file `UnicodeData.txt`, covering code points from U+2762 `HEAVY EXCLAMATION MARK ORNAMENT` through U+A770 `MODIFIER LETTER US`. It is not executable code; its "API" is the stable 15-field UnicodeData record format consumed by GCC and glibc-derived Unicode generation tools.

The slice includes the tail of Dingbats, Braille Patterns, supplemental arrows and mathematical operator blocks, Glagolitic, Latin Extended-C/D portions, Coptic, Georgian Supplement, Tifinagh, Ethiopic Extended, Cyrillic Extended-A/B portions, Supplemental Punctuation, CJK radicals and ideographic-description characters, CJK symbols, Hiragana, Katakana, Bopomofo, Hangul compatibility jamo, enclosed CJK/Hangul forms, CJK Unified Ideograph range sentinels, Yi syllables/radicals, Lisu, Vai, Cyrillic Extended-B, Bamum, modifier tone letters, and Latin Extended-D through U+A770.

## Data API And Record Contract

Every line in this chunk has 15 fields, matching the UnicodeData contract expected by local consumers such as `contrib/unicode/from_glibc/unicode_utils.py::fill_attribute`: code point, name, general category, canonical combining class, bidirectional class, decomposition mapping, decimal digit, digit, numeric value, mirrored flag, Unicode 1.0 name, comment, uppercase mapping, lowercase mapping, and titlecase mapping.

Important field distribution in this range:

- General categories include letters (`Lo`, `Lu`, `Ll`, `Lm`), symbols (`So`, `Sm`, `Sk`), punctuation (`Ps`, `Pe`, `Pi`, `Pf`, `Po`, `Pd`), numbers (`No`, `Nl`, `Nd`), marks (`Mn`, `Mc`, `Me`), and one space separator (`Zs` at U+3000).
- Bidirectional classes are mostly `L` and `ON`, with `NSM` for combining marks and `WS` for U+3000.
- The chunk contains 904 decomposition mappings, 126 numeric records, 323 mirrored records, 409 old-name aliases, and 415 simple case-mapping records.
- Combining classes are sparse but significant: most nonzero combining marks use class 230, with special classes 8, 9, 218, 222, 224, 228, and 232.

The chunk contains two compact range pairs that consumers must expand rather than treat as ordinary named characters:

- Lines 12283-12284: U+3400 `<CJK Ideograph Extension A, First>` through U+4DBF `<CJK Ideograph Extension A, Last>`.
- Lines 12349-12350: U+4E00 `<CJK Ideograph, First>` through U+9FFF `<CJK Ideograph, Last>`.

These sentinel pairs are part of the UnicodeData API. GCC's glibc-derived `utf8_gen.py` explicitly recognizes names ending in `, First>` and `, Last>` and emits ranges from them.

## Control Flow Implied For Consumers

Consumers process this chunk as a sequential table:

1. Split each row on semicolons and reject rows that do not produce exactly 15 fields.
2. Parse the first field as a hexadecimal code point.
3. Store scalar attributes for ordinary rows.
4. When a `First` sentinel is encountered, retain it until the matching `Last` sentinel, then expand or range-encode the inclusive code point span.
5. Apply downstream policies based on fields: category-based identifier classification, width generation, name-to-codepoint generation, normalization/decomposition logic, case mapping, numeric classification, mirrored punctuation handling, and combining-mark handling.

There are no branches in the data itself, but there are data-driven branches in consumers. Notable branch triggers visible here are CJK `First`/`Last` sentinels, decomposition tags such as `<compat>`, `<wide>`, `<super>`, and `<sub>`, nonzero canonical combining classes, mirrored punctuation flags, numeric values, and case-mapping fields.

## State Represented

This chunk represents Unicode character state for several compiler-facing concerns:

- Identifier and name tables: code point names, old names, and letter categories feed `makeucnid` and `makeuname2c` workflows described in `contrib/unicode/README`.
- Display width and locale charmap data: glibc-derived tools consume categories, combining classes, bidi classes, and range sentinels when generating UTF-8 and width data.
- Normalization and diagnostics: decomposition mappings include compatibility and canonical decompositions that matter to normalized identifier warnings and Unicode-name lookup.
- Case conversion: Glagolitic, Coptic, Georgian Supplement, Cyrillic Extended-B, Bamum-related letters, and Latin Extended-C/D records include simple upper/lower/title mappings.
- Numeric classification: enclosed numbers, Hangzhou numerals, ideographic annotation marks, Vai digits, and Bamum numeric letters expose decimal, digit, or numeric fields.
- Bidirectional and mirrored behavior: bracket, delimiter, and mathematical symbol records mark paired/mirrored characters, especially in ornamental and mathematical punctuation ranges.

## Dependencies And Integration Points

Local dependencies visible from the surrounding tree:

- `sources/gcc/contrib/unicode/README` documents this file as one of the upstream Unicode Consortium inputs used to regenerate `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` loads all `UnicodeData.txt` rows into `UNICODE_ATTRIBUTES` and maps these exact 15 fields into named dictionary keys.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` reads UnicodeData rows for UTF-8 charmap generation and has explicit control flow for `<..., First>` / `<..., Last>` ranges.
- `sources/gcc/libcpp/makeucnid.cc` and `sources/gcc/libcpp/makeuname2c.cc` are downstream tools named by the README; they depend on this table's names, ranges, categories, and normalization-related fields.
- Other Unicode data files in the same directory provide complementary state, especially `DerivedNormalizationProps.txt`, `DerivedCoreProperties.txt`, `EastAsianWidth.txt`, `NameAliases.txt`, `HangulSyllableType.txt`, `DerivedGeneralCategory.txt`, `GraphemeBreakProperty.txt`, and `emoji-data.txt`.

## Notable Data Patterns

- Mathematical and bracket-like code points from U+2768 onward include many `Ps`/`Pe` pairs and `mirrored=Y`, so any generator that derives paired punctuation must preserve row order and mirrored flags.
- U+2800..U+28FF Braille pattern records are dense `So` symbols with no decompositions or case mappings.
- U+2A0C, U+2A74..U+2A76, and U+2ADC demonstrate decomposition mappings in mathematical operators, including one canonical-looking decomposition `2ADD 0338` that crosses to U+0338 outside this chunk.
- U+2C00..U+2C5F Glagolitic has simple capital/lowercase pairs internal to the chunk.
- U+2C62..U+2C66 and nearby Latin Extended-C records map case to older Latin code points outside this chunk, such as U+026B, U+1D7D, U+027D, U+023A, and U+023E.
- U+2D00..U+2D2D Georgian small letters map to uppercase Georgian code points U+10A0..U+10CD outside this chunk.
- U+2DE0..U+2DFF, U+A674..U+A67D, U+A69E..U+A69F, and U+A6F0..U+A6F1 are combining marks with nonzero combining classes and `NSM` bidi class.
- U+3000 has category `Zs`, bidi `WS`, and a `<wide> 0020` compatibility decomposition, making it important for whitespace and width consumers.
- U+3099 and U+309A are combining kana sound marks with canonical combining class 8; U+309B and U+309C compatibility-decompose to space plus those combining marks.
- U+3131..U+318E Hangul Compatibility Jamo mostly decompose to Hangul Jamo code points outside this chunk.
- Enclosed CJK/Hangul records in U+3200 onward have many compatibility decompositions to ASCII punctuation, Hangul Jamo, CJK ideographs, or numeric values.
- Yi syllables and radicals from U+A000 onward are predominantly `Lo`; Vai digits U+A620..U+A629 are true decimal digits (`Nd`) with decimal, digit, and numeric fields populated.
- The final row, U+A770 `MODIFIER LETTER US`, has `<super> A76F`, pointing backward inside this same chunk.

## Risks

- Sampling or line-based truncation would corrupt the two CJK range pairs. Consumers must see both `First` and `Last` rows together, or U+3400..U+4DBF and U+4E00..U+9FFF may be lost or treated as two pseudo-characters.
- A parser that assumes every decomposition target is inside the same slice will fail; many decomposition targets point to ASCII, combining marks, Hangul Jamo, CJK ideographs, and Latin/Georgian code points outside this chunk.
- A parser that only reads decimal digit fields will miss numeric characters represented only in the digit or numeric fields, such as enclosed numbers, Hangzhou numerals, and Bamum numeric letters.
- Case mapping is not closed over the chunk. Some mappings are internal, but Georgian, Latin Extended-C, and other mappings point to code points in earlier chunks.
- Treating names in angle brackets uniformly as invalid pseudo-names would break legitimate range sentinels and compatibility tags. The name field uses angle-bracket sentinel names, while the decomposition field uses angle-bracket decomposition tags.
- Mirrored punctuation and paired bracket data are distributed across many adjacent rows; regenerators should preserve sorted code point order to keep range compression and diagnostics stable.
- Unicode version skew is a repository-level risk: `README` indicates synchronized updates across multiple Unicode data files and glibc-derived scripts, so editing this file alone can desynchronize generated GCC tables.

## Unresolved Cross-Chunk References

- Earlier code points are referenced by decomposition mappings: ASCII U+0020, U+0028, U+0029, U+003A, U+003D; combining U+0338; integral U+222B; Hangul Jamo U+1100-series; Latin U+023A, U+023E, U+0240, U+026B, U+027D, U+1D7D; Georgian U+10A0..U+10CD; and many CJK base ideographs.
- Earlier chunks likely contain the beginning of the Dingbats block before U+2762 and the UnicodeData header/initial records needed to understand global ordering.
- Later chunks continue after U+A770 with additional Latin Extended-D, modifier letters, combining marks, and later Unicode planes; whole-file research must confirm whether case mappings, decomposition targets, and generated-name ranges are closed only at the full-file level.
- The meaning of identifier eligibility is not derivable from this chunk alone because GCC combines `UnicodeData.txt` with `DerivedNormalizationProps.txt` and `DerivedCoreProperties.txt`.
- Display width cannot be concluded from this chunk alone because GCC's wcwidth workflow also depends on `EastAsianWidth.txt`, emoji data, and glibc width logic.


### chunk_c65ec0149565_0004 lines 14216-18602

# Chunk Research: chunk_c65ec0149565_0004

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 14216-18602

## Scope And Role

This chunk is a middle slice of GCC's vendored Unicode `UnicodeData.txt` file. It is data, not executable source: each visible line is a 15-field semicolon-delimited Unicode Character Database record. The chunk starts at `A771;LATIN SMALL LETTER DUM` and ends at `1084E;IMPERIAL ARAMAIC LETTER SAMEKH`, so it crosses many Unicode blocks and does not align with a semantic file or script boundary.

The range contains 4,387 records. Most records are assigned characters, but the slice also contains Unicode range sentinel pairs for Hangul syllables, surrogate ranges, and private-use ranges. GCC uses this file as an input to reproducible Unicode table generation, including libcpp identifier data, Unicode-name lookup data, and wcwidth-related output.

## APIs And Data Shape

There are no functions, classes, exported symbols, or runtime APIs in this chunk. The effective API is the UnicodeData record contract consumed by scripts and generators:

- Field 1: code point in uppercase hexadecimal, such as `A771` or `1084E`.
- Field 2: character name or range sentinel name.
- Field 3: general category.
- Field 4: canonical combining class.
- Field 5: bidirectional class.
- Field 6: decomposition mapping, including tagged compatibility mappings such as `<super>`, `<wide>`, and `<narrow>`.
- Fields 7-9: decimal digit, digit, and numeric values.
- Field 10: mirrored flag.
- Fields 11-12: old Unicode 1.0 name and ISO comment fields.
- Fields 13-15: uppercase, lowercase, and titlecase simple case mappings.

The visible data includes these major groups:

- Late Latin Extended-D and modifier letters around `A771..A7FF`, including many simple uppercase/lowercase mappings.
- Syloti Nagri, Phags-pa, Saurashtra, Devanagari extended signs, Kayah Li, Rejang, Javanese, Myanmar Extended-B, Cham, Tai Viet, Meetei Mayek, Ethiopic, and Cherokee supplement records in the `A8xx..ABxx` region.
- Hangul syllable range sentinels `AC00;<Hangul Syllable, First>` and `D7A3;<Hangul Syllable, Last>`.
- Surrogate range sentinel records `D800..DFFF` with category `Cs`.
- Private-use range sentinels `E000;<Private Use, First>` and `F8FF;<Private Use, Last>` with category `Co`.
- CJK Compatibility Ideographs and compatibility presentation forms from `F900` through the `FFxx` fullwidth/halfwidth forms.
- Supplementary-plane scripts and symbols from `10000` through `1084E`, including Linear B, Aegean and Greek numeric symbols, Old Italic, Gothic, Old Permic, Ugaritic, Old Persian, Deseret, Shavian, Osmanya, Osage, Elbasan, Caucasian Albanian, Vithkuqi, Todhri, Linear A, Cypriot, and the start of Imperial Aramaic.

Summary counts in this line range: `Lo` is dominant with 3,034 records. Other visible categories include `Ll` 333, `Lu` 192, `Mn` 125, `Po` 89, `No` 88, `Nd` 80, `Lm` 78, `Nl` 60, `Mc` 49, plus smaller sets of symbols, punctuation, currency signs, controls/format characters, private-use, and surrogates. There are 1,608 records with decomposition mappings, 80 decimal digit records, 235 records with numeric values, 20 mirrored characters, 258 records with uppercase mappings, 192 with lowercase mappings, and 258 with titlecase mappings.

## Control Flow

This chunk has no runtime control flow. Processing is driven by consumers that iterate the file in code-point order and interpret each line's fields.

Important consumer-side control flow visible in the repository:

1. `contrib/unicode/from_glibc/unicode_utils.py` parses `UnicodeData.txt` with `split(';')`, requires exactly 15 fields, ignores `Cs` surrogate records for its attribute dictionary, and expands valid `First`/`Last` range pairs into per-code-point attributes.
2. `contrib/unicode/from_glibc/utf8_gen.py` uses the same record stream to produce UTF-8 charmap lines. It expands non-surrogate ranges such as Hangul and private use, but comments surrogate records instead of treating them as ordinary characters.
3. `contrib/unicode/gen_wcwidth.py` drives the glibc-derived UTF-8 generation and converts the result into GCC's generated wcwidth header.
4. The README-documented `libcpp/makeucnid` invocation consumes `UnicodeData.txt` with normalization and derived-property files to produce `libcpp/ucnid.h`.
5. The README-documented `libcpp/makeuname2c` invocation consumes `UnicodeData.txt` and `NameAliases.txt` to produce `libcpp/uname2c.h`.

Within this chunk, sequencing matters because range sentinels must appear as adjacent, ordered pairs and because consumers assume monotonically increasing code points.

## State And Invariants

The state is immutable upstream Unicode data checked into GCC source control. The main invariants are structural rather than algorithmic:

- Every record must remain 15 semicolon-delimited fields.
- Code points must stay sorted and unique, except that range expansion is represented by `First`/`Last` sentinel pairs rather than every scalar value.
- `First` and `Last` range records must match on all fields except the code point and the `, First>` / `, Last>` suffix convention.
- Surrogates are present in `UnicodeData.txt` as `Cs` range sentinels but are not Unicode scalar values; consumers deliberately special-case or ignore them.
- Numeric fields must retain the UnicodeData distinction between decimal digit, digit, and numeric values.
- Case mapping fields are simple one-code-point mappings, not full case-folding data.
- Decomposition mappings are raw UCD mappings; tagged compatibility forms such as `<super>`, `<wide>`, and `<narrow>` are semantically different from canonical decompositions.

The chunk includes combining marks with nonzero combining classes: most records have class `0`, but visible nonzero classes include `7`, `9`, `26`, `220`, and `230`. Width, identifier, normalization, and display behavior can depend on these fields even though this file itself only stores them.

## Dependencies

Direct dependencies and consumers visible from the repository include:

- `sources/gcc/contrib/unicode/README`, which defines this file as one of the Unicode Consortium inputs used to regenerate GCC Unicode tables.
- `sources/gcc/contrib/unicode/unicode-license.txt`, which governs the vendored Unicode data files.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which builds `UNICODE_ATTRIBUTES` from this file and validates field count and range-pair consistency.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py`, which consumes raw UnicodeData lines for CHARMAP and width generation.
- `sources/gcc/contrib/unicode/gen_wcwidth.py`, which orchestrates GCC wcwidth table generation from the glibc-derived output.
- `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt` and `DerivedCoreProperties.txt`, which are paired with `UnicodeData.txt` for identifier table generation.
- `sources/gcc/contrib/unicode/NameAliases.txt`, paired with `UnicodeData.txt` for Unicode-name-to-code-point lookup generation.
- `sources/gcc/contrib/unicode/EastAsianWidth.txt`, `HangulSyllableType.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and `DerivedGeneralCategory.txt`, which provide related properties used by adjacent Unicode generation scripts.
- `sources/gcc/libcpp/makeucnid.cc` and `sources/gcc/libcpp/makeuname2c.cc`, referenced by the README as compiled generators that consume this data.

External dependency is the Unicode Character Database version vendored in this directory. The nearby ChangeLog and README indicate the directory has been updated to Unicode 17.0.0-era data.

## Risks And Edge Cases

- Treating this as normal hand-editable text is risky. A single changed semicolon, missing field, unsorted code point, or altered range sentinel can break multiple generators.
- The chunk begins in the middle of a Unicode block and ends in the middle of the Imperial Aramaic block. Per-file analysis must merge neighboring chunks before making whole-block conclusions.
- The Hangul syllable range is represented by only two lines but expands to many code points in consumers. Tools that do not understand `First`/`Last` pairs will undercount or omit Hangul syllables.
- Surrogates are deliberately present but invalid as Unicode scalar values. Consumers diverge: `unicode_utils.py` ignores `Cs`, while `utf8_gen.py` comments surrogate charmap lines for glibc compatibility.
- Private-use range sentinels are ordinary range sentinels to some consumers but carry no standardized names or character semantics.
- Compatibility decomposition records in `F900..FFEE` and modifier-letter records such as `10781..107BA` can affect normalization and display-width assumptions. Collapsing tagged decompositions into canonical mappings would be wrong.
- Numeric-looking ideographs and number symbols have numeric values without necessarily being `Nd`. Consumers must not infer decimal-digit behavior from field 9 alone.
- Bidirectional classes vary across this slice, including `L`, `R`, `AL`, `NSM`, `ON`, `EN`, `ET`, `ES`, and `CS`; display or identifier code that assumes all visible scripts are left-to-right would be wrong.

## Unresolved Cross-Chunk References

- Lines before 14216 contain the beginning of Latin Extended-D and earlier UnicodeData records; several case mappings in this chunk point to code points outside the requested range, such as `0265`, `0266`, `025C`, and related phonetic letters.
- Lines after 18602 continue the Imperial Aramaic block and the rest of supplementary-plane UnicodeData records. The chunk does not establish where that block closes.
- Whole-file range validation requires checking all `First`/`Last` pairs outside this chunk as well as the pairs visible here.
- Whole-file Unicode version consistency depends on matching this file with the sibling UCD files in `contrib/unicode`, especially derived properties, East Asian width, grapheme break, emoji, and name alias data.
- Generated outputs such as `libcpp/ucnid.h`, `libcpp/uname2c.h`, `libcpp/generated_cpp_wcwidth.h`, and libstdc++ Unicode data are not in this chunk; this report only identifies the visible input data and its local generator dependencies.


### chunk_b74e52dc01b0_0005 lines 18603-23855

# Chunk Research: chunk_b74e52dc01b0_0005

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 18603-23855

## Scope

This chunk is a data-only region of Unicode `UnicodeData.txt`, covering 5,253 records from code point `1084F` through `13143`. It starts in the middle of the Imperial Aramaic block at `1084F;IMPERIAL ARAMAIC LETTER AYIN` and ends in the middle of the Egyptian Hieroglyphs block at `13143;EGYPTIAN HIEROGLYPH G005`.

The records are semicolon-delimited Unicode character database rows. Every visible row has 15 fields. There are no executable functions, classes, or local control constructs in this source chunk; the effective API is the stable UnicodeData row contract consumed by GCC's Unicode generation tools.

## APIs And Data Contract

Each line exposes one Unicode scalar value and its properties in the standard `UnicodeData.txt` order:

- Code point, character name, general category, canonical combining class, bidi class, decomposition mapping, decimal digit value, digit value, numeric value, bidi mirrored flag, old name, ISO comment, simple uppercase mapping, simple lowercase mapping, and simple titlecase mapping.
- General categories present in this chunk are `Lo`, `Lu`, `Ll`, `Lm`, `Mn`, `Mc`, `Nd`, `Nl`, `No`, `Po`, `Pd`, `So`, `Sm`, `Sc`, and `Cf`.
- Bidi classes present are `L`, `R`, `AL`, `NSM`, `AN`, `ON`, and `ET`.
- The chunk contains no `<..., First>` / `<..., Last>` range marker pairs. Consumers should treat all rows in this range as explicit single-code-point records.

The GCC-side consumers visible outside this chunk are documented in `sources/gcc/contrib/unicode/README`: `UnicodeData.txt` feeds reproducible generation of `libcpp/ucnid.h`, `libcpp/uname2c.h`, and width-related data. The glibc-derived `from_glibc/unicode_utils.py` parser stores these rows in `UNICODE_ATTRIBUTES` and depends on exactly 15 semicolon-separated fields. `libcpp/makeucnid.cc` reads code point, combining class, bidi field position, and decomposition data for identifier normalization tables. `libcpp/makeuname2c.cc` reads code point and names for Unicode name-to-codepoint lookup generation.

## Content Summary

The chunk is dominated by supplementary-plane scripts and symbols:

- Right-to-left historic scripts and numerics near `1084F..10FFF`: Imperial Aramaic tail, Palmyrene, Nabataean, Hatran, Phoenician, Lydian, Sidetic, Meroitic, Kharoshthi, Old South Arabian, Old North Arabian, Manichaean, Avestan, Inscriptional Parthian, Inscriptional Pahlavi, Psalter Pahlavi, Old Turkic, Old Hungarian, Hanifi Rohingya, Garay, Rumi, Yezidi, Arabic extended devotional signs, Old Sogdian, Sogdian, Old Uyghur, Chorasmian, and Elymaic.
- Brahmic and other Indic-derived scripts from `11000..11F5A`: Brahmi, Kaithi, Sora Sompeng, Chakma, Mahajani, Sharada, Sinhala Archaic Numbers, Khojki, Multani, Khudawadi, Grantha, Tulu-Tigalari, Newa, Tirhuta, Siddham, Modi, Takri, Ahom, Dogra, Dives Akuru, Nandinagari, Zanabazar Square, Soyombo, Bhaiksuki, Marchen, Masaram Gondi, Gunjala Gondi, Tolong Siki, Makasar, and Kawi.
- Additional symbol/numeric blocks include Mongolian birga marks, Myanmar Pao and Eastern Pwo Karen digits, Warang Citi, Tamil supplementary symbols, Cuneiform and Cuneiform numeric records, Cypro-Minoan, and the beginning of Egyptian Hieroglyphs.

Category distribution in this line range is:

- `Lo`: 3,663 records.
- `Mn`: 371 records.
- `No`: 290 records.
- `Nd`: 220 records.
- `Po`: 194 records.
- `Mc`: 143 records.
- `Nl`: 111 records.
- `Lu`: 105 records.
- `Ll`: 105 records.
- Smaller categories: `So` 37, `Lm` 4, `Sc` 4, `Cf` 2, `Pd` 2, `Sm` 2.

## Control Flow

There is no runtime control flow in the file itself. The relevant processing flow comes from external generators:

1. A generator reads `UnicodeData.txt` sequentially.
2. Each visible line in this chunk is split on semicolons and validated as a 15-field record.
3. The code point hex field is converted to an integer key.
4. Name, category, combining class, bidi class, numeric fields, decomposition, and case mapping fields are stored or selectively consumed depending on the generator.
5. Empty fields are meaningful and represent absent values, not missing columns.

Important control-flow implications for this chunk:

- Sparse code point gaps are normal and must not be filled unless another Unicode data file or generator rule does so. Examples include the large gaps `11DE9 -> 11EE0`, `11FF1 -> 11FFF`, `12399 -> 12400`, `12543 -> 12F90`, and `12FF2 -> 13000`.
- Since no range marker rows appear here, the glibc-derived range expansion path for `<..., First>` and `<..., Last>` is not exercised inside the chunk.
- The final record `13143` is not the end of its script block; downstream processing must continue into following chunks for the rest of Egyptian Hieroglyph records.

## State And Invariants

State represented by this chunk is the Unicode property table for explicit scalar values in `1084F..13143`.

Notable invariants visible in the data:

- All rows have canonical combining class `0` except combining marks whose general categories are mostly `Mn` or `Mc`; the combining class field still remains numeric text.
- All rows have bidi mirrored flag `N`; this chunk contributes no mirrored characters.
- Decomposition mappings are rare: 20 records have a non-empty decomposition field. These are canonical-looking two-code-point decompositions for Kaithi, Chakma, Grantha, Tulu-Tigalari, Tirhuta, Siddham, and Dives Akuru signs.
- Simple case mappings occur only in Old Hungarian, Garay, and Warang Citi records. The chunk contains 105 uppercase and 105 lowercase letters, with 210 total records carrying simple case mapping fields.
- Numeric data is substantial: 629 records carry decimal, digit, or numeric values. Decimal digit ranges include `10D30..10D39`, `10D40..10D49`, `11066..1106F`, `110F0..110F9`, `11136..1113F`, `111D0..111D9`, `112F0..112F9`, `11450..11459`, `114D0..114D9`, `11650..11659`, `116C0..116C9`, `116D0..116E3`, `11730..11739`, `118E0..118E9`, `11950..11959`, `11BF0..11BF9`, `11C50..11C59`, `11D50..11D59`, `11DA0..11DA9`, `11DE0..11DE9`, and `11F50..11F59`.
- Two format controls are present: `110BD;KAITHI NUMBER SIGN` and `110CD;KAITHI NUMBER SIGN ABOVE`, both category `Cf`.
- Tamil supplementary signs include four currency symbols at `11FDD..11FE0`, with category `Sc` and bidi class `ET`.

## Dependencies

This chunk has no include/import dependencies of its own, but its correctness is tied to external generator assumptions:

- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` depends on the field count and stores all visible fields, including `name`, `category`, `combining`, `bidi`, `decomposition`, numeric fields, `mirrored`, and case mappings.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` consumes parsed Unicode attributes when generating UTF-8 locale/width data.
- `sources/gcc/libcpp/makeucnid.cc` depends on decomposition mappings and combining classes for normalization-related identifier tables, cross-checking decomposition code points against identifier validity flags from other input files.
- `sources/gcc/libcpp/makeuname2c.cc` depends on the character names in this chunk for name lookup generation and generated-name handling for ranges elsewhere.
- Other Unicode data files in the same directory, especially `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `DerivedGeneralCategory.txt`, `EastAsianWidth.txt`, and `NameAliases.txt`, provide related properties not encoded directly in this chunk.

## Risks

The main risk is treating this as free-form text rather than a strict Unicode database table. Removing empty trailing fields, changing semicolon counts, or normalizing names would break parsers that expect exact UnicodeData layout.

Sparse ranges are another risk. The gaps between records are intentional unassigned or externally handled code point intervals. A generator or manual analysis that assumes continuity from the first to last code point would create false characters.

The chunk begins and ends inside larger script blocks. Any per-script summary, generated-name table, width table, or identifier table that uses only this chunk would be incomplete for Imperial Aramaic and Egyptian Hieroglyphs.

The decomposition field references code points that may be defined earlier in the same chunk, later in the same chunk, or in adjacent chunks. For example, Tulu-Tigalari decompositions reference other `113xx` records, while Kaithi and Chakma decompositions reference nearby records. A chunk-local consumer must still resolve decompositions against the full UnicodeData-derived table.

Case mappings are local for Old Hungarian, Garay, and Warang Citi in this chunk, but consumers must not assume all cased scripts live entirely inside this slice. Cross-file generation must continue to merge case data from all chunks.

Numeric values include integers, large values, and fractions such as Meroitic twelfths and Kharoshthi halves. Consumers that parse only decimal integers would lose valid Unicode numeric data.

## Unresolved Cross-Chunk References

- Lines before 18603 contain the earlier Imperial Aramaic letters `10840..1084E`; this chunk starts at `1084F`.
- Lines after 23855 continue the Egyptian Hieroglyphs block from `13144` onward; this chunk ends at `EGYPTIAN HIEROGLYPH G005`.
- Decomposition targets and case mapping targets must be resolved against the full `UnicodeData.txt`, not this isolated slice.
- Derived identifier eligibility, normalization quick-checks, grapheme properties, East Asian width, and aliases are defined in separate Unicode data files and cannot be fully inferred from this chunk.
- The generated outputs named in the README, including `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`, are outside this source range, so this chunk alone cannot confirm final table compression or emitted lookup layout.


### chunk_466aba5c535b_0006 lines 23856-29094

# Chunk Research: chunk_466aba5c535b_0006

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 23856-29094

## Overview

This chunk is a data-only slice of GCC's checked-in Unicode Character Database `UnicodeData.txt`. It starts in the middle of the Egyptian Hieroglyphs block at `13144;EGYPTIAN HIEROGLYPH G006` and ends in the middle of the Anatolian Hieroglyphs block at `145C9;ANATOLIAN HIEROGLYPH A405`.

The visible range contains 5,239 UnicodeData records:

- 4,781 Egyptian Hieroglyph-related records, including the tail of the base Egyptian Hieroglyphs block, Egyptian Hieroglyph format/control/modifier records, and generated-name-style `EGYPTIAN HIEROGLYPH-xxxxx` records.
- 458 Anatolian Hieroglyph records from `14400` through `145C9`.
- General categories: 5,207 `Lo`, 16 `Cf`, and 16 `Mn`.
- Bidirectional classes: 5,223 `L` and 16 `NSM`.

There are no decompositions, numeric values, mirrored glyph changes, old names, comments, or simple uppercase/lowercase/titlecase mappings in this chunk.

## APIs

No C, C++, Python, or shell APIs are defined here. The practical API is the `UnicodeData.txt` record format consumed by GCC's Unicode table generators.

Each visible row uses the standard semicolon-delimited UnicodeData fields:

```text
Code;Name;General_Category;Canonical_Combining_Class;Bidi_Class;Decomposition;Decimal;Digit;Numeric;Bidi_Mirrored;Unicode_1_Name;ISO_Comment;Simple_Uppercase;Simple_Lowercase;Simple_Titlecase
```

Visible field behavior:

- Code points are uppercase hexadecimal scalar values, one record per line.
- Names are stable Unicode character names or generated-name-style labels such as `EGYPTIAN HIEROGLYPH-13460`.
- `General_Category` is mostly `Lo`, with `Cf` for Egyptian Hieroglyph joiner/insertion/enclosure controls and `Mn` for mirror/damage modifiers.
- `Canonical_Combining_Class` is `0` for every visible row, including the `Mn` damage/modifier records.
- `Bidi_Class` is `L` for normal letters and format controls, and `NSM` for the 16 nonspacing mark records.
- `Bidi_Mirrored` is `N` throughout.
- Decomposition, numeric, legacy-name/comment, and simple case-mapping fields are empty throughout.

Local consumers of this data-file API include:

- `sources/gcc/libcpp/makeucnid.cc`, which reads code point, combining class, bidi/decomposition position, and decomposition mappings from `UnicodeData.txt` while building identifier normalization tables.
- `sources/gcc/libcpp/makeuname2c.cc`, which reads code point and name fields to build Unicode name-to-code-point lookup data, including generated-range handling.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` and `utf8_gen.py`, which parse UnicodeData records for glibc-compatible Unicode and wcwidth generation.
- `sources/gcc/contrib/unicode/README`, which documents `UnicodeData.txt` as one of the authoritative inputs used to regenerate `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`.

## Control Flow

There is no executable control flow in this chunk. Parser control flow is imposed by consumers that stream the file in line order:

1. Split each row on semicolons.
2. Parse the hexadecimal code point.
3. Use fields such as name, category, combining class, bidi class, and decomposition depending on the generator.
4. Preserve UnicodeData ordering and treat absent code points as unassigned/reserved, not as parse errors.

Chunk-local ordering is ascending by code point. Two visible discontinuities are significant:

- `13455` is followed by `13460`, leaving unassigned/reserved code points between the visible Egyptian Hieroglyph damage modifier records and the generated-name-style Egyptian Hieroglyph range.
- `143FA` is followed by `14400`, transitioning from Egyptian Hieroglyph records to Anatolian Hieroglyph records.

The chunk boundaries are not semantic boundaries. The first line follows `13143;EGYPTIAN HIEROGLYPH G005` from the previous chunk, and the next line after this range is `145CA;ANATOLIAN HIEROGLYPH A406`.

## State

The chunk contributes static Unicode character-property state:

- `U+13144..U+1342F`: 748 visible tail records from the base Egyptian Hieroglyphs block, starting at `EGYPTIAN HIEROGLYPH G006`.
- `U+13430..U+1343F`: 16 Egyptian Hieroglyph format controls, all `Cf`, covering vertical/horizontal joiners, insert controls, overlay, segment boundaries, and enclosure controls.
- `U+13440`: `EGYPTIAN HIEROGLYPH MIRROR HORIZONTALLY`, category `Mn`, bidi class `NSM`.
- `U+13441..U+13446`: six Egyptian Hieroglyph blank/lost-sign letter records, category `Lo`.
- `U+13447..U+13455`: 15 Egyptian Hieroglyph damage modifier records, category `Mn`, bidi class `NSM`.
- `U+13460..U+143FA`: 3,995 generated-name-style Egyptian Hieroglyph records, all `Lo`.
- `U+14400..U+145C9`: 458 Anatolian Hieroglyph records, all `Lo`, ending at `ANATOLIAN HIEROGLYPH A405`.

All visible records have canonical combining class `0`, no decomposition mapping, and no case mapping. For normalization-oriented consumers, this chunk therefore mainly contributes combining-class zeros and confirms absence of decompositions. For name lookup consumers, it contributes a large set of Egyptian and Anatolian character names, including generated-name-style Egyptian entries that must remain compatible with `makeuname2c.cc`'s generated range logic.

## Dependencies

This chunk depends on the Unicode Character Database `UnicodeData.txt` format and on the rest of the Unicode input set in `sources/gcc/contrib/unicode/`.

Important local dependencies:

- `sources/gcc/contrib/unicode/README` defines the regeneration workflow and identifies `UnicodeData.txt` as an authoritative input.
- `sources/gcc/contrib/unicode/unicode-license.txt` supplies the license context for the checked-in Unicode data.
- `sources/gcc/libcpp/makeucnid.cc` depends on this file's field positions for combining class and decomposition parsing.
- `sources/gcc/libcpp/makeuname2c.cc` depends on this file's code point/name fields and on generated-name/range conventions.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` stores parsed UnicodeData records for later generation steps.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` uses UnicodeData category data together with companion files such as `EastAsianWidth.txt` and `HangulSyllableType.txt`.
- Companion UCD files such as `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `PropList.txt`, `EastAsianWidth.txt`, and `NameAliases.txt` provide properties that are not encoded in this chunk.

The chunk itself has no includes, imports, functions, classes, macros, or runtime dependencies.

## Risks

- Manual edits to code point names or categories can desynchronize generated GCC tables from the Unicode version represented by the data files.
- Generated-name-style entries such as `EGYPTIAN HIEROGLYPH-13460` are likely validated by name-generation logic in `makeuname2c.cc`; changing spelling, zero padding, or range continuity can break generation or name lookup compression.
- Consumers that assume contiguous code points inside a script block must account for the gaps after `13455` and `143FA`.
- `Cf` Egyptian Hieroglyph controls are bidi class `L`, while the `Mn` mirror/damage modifiers are `NSM`; category-only parsing may miss this distinction.
- The 16 `Mn` records have canonical combining class `0`; consumers must not infer a nonzero combining class from the `Mn` category.
- Because there are no decomposition or case fields here, a parser bug that shifts semicolon positions could still parse many empty fields without obvious local symptoms.
- Chunk-local counts are not whole-block totals. Both the opening Egyptian Hieroglyphs block and the closing Anatolian Hieroglyphs block continue outside this range.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier Egyptian Hieroglyph records from the start of the block through `13143;EGYPTIAN HIEROGLYPH G005`.
- The next chunk continues Anatolian Hieroglyph records beginning with `145CA;ANATOLIAN HIEROGLYPH A406`.
- Whole-file research must reconcile this chunk with `makeuname2c.cc`'s generated ranges to confirm whether all visible generated-name-style Egyptian records are intentionally compressed in generated name lookup output.
- Whole-file validation must combine this data with `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `PropList.txt`, `EastAsianWidth.txt`, and `NameAliases.txt` to explain final identifier, normalization, width, and name-alias behavior.
- The final per-file report should avoid treating the chunk's first and last records as block boundaries; both are artificial chunk boundaries.


### chunk_3f9aaa9941f4_0007 lines 29095-34200

# Chunk Research: chunk_3f9aaa9941f4_0007

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 29095-34200

## Scope

This chunk is a contiguous slice of the Unicode Character Database `UnicodeData.txt`. It contains 5,106 semicolon-delimited character property records, starting at line 29095 with `145CA;ANATOLIAN HIEROGLYPH A406` and ending at line 34200 with `1D2E1;MAYAN NUMERAL ONE`. The range begins in the middle of the Anatolian Hieroglyphs block and ends near the beginning of the Mayan numeral block.

The visible records cover these major runs:

- Anatolian Hieroglyphs tail: U+145CA..U+14646, all `Lo`.
- Gurung Khema: U+16100..U+16139, including letters, vowel signs, combining signs, and decimal digits.
- Bamum supplement: U+16800..U+16A38, all `Lo`.
- Mro, Tangsa, Bassa Vah, Pahawh Hmong, Kirat Rai, Medefaidrin, Beria Erfe, and Miao script data.
- Tangut, Tangut components, Khitan small script, Kana/Hentaigana, Nushu, Duployan, shorthand format controls, and large symbol ranges around U+1CC00..U+1CFC3.
- Znamenny, Byzantine musical symbols, musical symbols, ancient Greek musical notation, Kaktovik numerals, and the first two Mayan numerals.

General category distribution in this chunk is `Lo=3261`, `So=1348`, `Mn=129`, `Mc=68`, `Nd=60`, `No=52`, `Lu=57`, `Ll=57`, `Lm=40`, `Po=18`, `Cf=12`, `Nl=3`, and `Sm=1`. Bidi classes are mostly `L=4192`, with `ON=763`, `NSM=129`, `BN=12`, and `EN=10`.

## Data API

Each line is a UnicodeData record with 15 positional fields:

`code;name;general_category;canonical_combining_class;bidi_class;decomposition;decimal;digit;numeric;bidi_mirrored;unicode_1_name;iso_comment;simple_uppercase;simple_lowercase;simple_titlecase`

The file is consumed as an authoritative data API rather than executable code. Local GCC Unicode tooling that depends on this family of data includes `sources/gcc/contrib/unicode/gen-printable-chars.py`, `gen-combining-chars.py`, `gen_wcwidth.py`, `gen_libstdcxx_unicode_data.py`, and the glibc-derived helpers under `sources/gcc/contrib/unicode/from_glibc/`. Some current scripts use Python's `unicodedata` or extracted derived-property files instead of reading `UnicodeData.txt` directly, but this file remains one of the versioned UCD inputs kept in the repository.

Fields visibly relevant in this chunk:

- General category drives printable/escape classification and script/table generation. Notable non-printable format controls are the 12 `Cf` records in the shorthand and musical-symbol ranges.
- Canonical combining class is usually `0`, but 49 records have non-zero classes: Bassa Vah tones, Pahawh Hmong tone marks, Vietnamese alternate reading marks, Duployan double mark, musical combining marks, and Greek musical combining marks.
- Bidi class distinguishes the ordinary left-to-right script data from nonspacing marks (`NSM`), boundary-neutral format controls (`BN`), other-neutral symbols (`ON`), and outlined decimal digits (`EN`).
- Decomposition mappings occur on 60 records, including Gurung Khema vowel-sign compositions, Kirat Rai vowels, outlined Latin/digit compatibility mappings, and musical-symbol decompositions.
- Numeric values occur on 115 records, covering decimal digit sets, other numeric symbols, Yangqin numeric signs including `3/2`, Kaktovik numerals, and the visible beginning of Mayan numerals.
- Simple case mappings occur for Medefaidrin and Beria Erfe uppercase/lowercase pairs. Medefaidrin has 32 uppercase and 32 lowercase records; Beria Erfe has 25 uppercase and 25 lowercase records.

## Control Flow

There is no runtime control flow inside the data file. Consumer control flow is parser-driven:

- A parser reads lines sequentially, splits on semicolons, converts the first field from hexadecimal to an integer code point, and interprets later fields by fixed position.
- Code point order is monotonically increasing but not contiguous. Consumers must tolerate gaps as unassigned or supplied by other derived data files.
- The `<Tangut Ideograph, First>` / `<Tangut Ideograph, Last>` and `<Tangut Ideograph Supplement, First>` / `<Tangut Ideograph Supplement, Last>` pairs are range sentinels. Parsers that expand UnicodeData ranges must synthesize properties across U+17000..U+187FF and U+18D00..U+18D1E rather than treating only the two sentinel lines as assigned characters.
- Singletons and compact ranges are interleaved. Tangut ideographs use sentinel pairs, while Tangut components, Khitan small script, Nushu, musical notation, and most scripts are explicit one-record-per-codepoint entries.
- Normalization-aware consumers must follow decomposition mappings recursively. Several mappings refer to earlier records in this same chunk, while outlined Latin/digit mappings reference ASCII code points outside the chunk.

## State And Invariants

The persistent state represented by the chunk is Unicode character property state for U+145CA through U+1D2E1, with large gaps between assigned ranges. Important invariants visible here:

- Every visible record has `Bidi_Mirrored=N`; no mirrored-character state is introduced in this range.
- Most records have empty legacy-name/comment and decimal/digit/numeric/case fields; consumers must distinguish empty fields from zero values.
- Decimal digits in this chunk are complete 0-9 runs for Gurung Khema, Mro, Tangsa, Pahawh Hmong, Kirat Rai, and outlined digits. The first five digit sets use bidi `L`; outlined digits use bidi `EN` and compatibility decomposition to ASCII digits.
- Medefaidrin and Beria Erfe case mappings are internally paired: capital records map to lowercase code points, and lowercase records map back to uppercase/titlecase code points.
- Combining-class state is concentrated in known mark ranges. Non-zero classes include `1`, `6`, `9`, `216`, `220`, `226`, and `230`; consumers that only test `general_category` would miss the distinction between spacing marks, nonspacing marks, and non-zero canonical combining behavior.
- The visible `Cf` records are not printable under GCC's local `gen-printable-chars.py` policy because that script treats all `C*` categories as non-printable.

## Dependencies

This chunk depends on the UnicodeData record schema and on Unicode version consistency with the other files in `sources/gcc/contrib/unicode/`, including `DerivedGeneralCategory.txt`, `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `PropList.txt`, `NameAliases.txt`, and `emoji-data.txt`.

Local generators and downstream tables depend on this kind of data in different ways:

- `gen-printable-chars.py` classifies code points by general category and excludes `C*` categories.
- `gen-combining-chars.py` classifies code points through Python `unicodedata.combining`, which corresponds to canonical combining class state represented in this file.
- `gen_wcwidth.py` delegates width data to glibc's Unicode generation scripts, which use UCD inputs from the same directory family.
- `gen_libstdcxx_unicode_data.py` reads derived UCD files to produce libstdc++ width, escape, grapheme, and Indic conjunct tables; those derived files must agree with the assignments and categories in `UnicodeData.txt`.
- The glibc-derived `unicode_utils.py` parser documents direct field extraction for `category`, `combining`, `bidi`, decomposition, numeric, mirrored, and case-mapping attributes.

## Risks And Edge Cases

The main implementation risk is treating the file as ordinary CSV or as a complete contiguous codepoint list. Empty fields are significant, semicolon positions are the contract, and gaps are meaningful.

The Tangut `<First>`/`<Last>` records are a high-risk parser case. A consumer that does not expand sentinel ranges will undercount thousands of assigned `Lo` code points and produce incorrect printable, identifier, or width behavior for Tangut ideographs.

The line range starts and ends inside logical Unicode blocks. Chunk-local summaries must not infer full block coverage for Anatolian Hieroglyphs or Mayan numerals; earlier Anatolian records and later Mayan numerals are outside this chunk.

Numeric parsing must support both integer and fractional numeric values. The Yangqin sign at U+16FF5 has numeric value `3/2`; treating numeric fields as integers only would fail on this visible record.

Compatibility decompositions such as `<font> 0041` for outlined Latin letters and `<font> 0030` for outlined digits include tags and references outside this chunk. A parser expecting plain hex codepoint lists only will mishandle these fields.

Musical-symbol records combine several tricky properties: symbol categories, canonical combining classes, spacing combining marks (`Mc`), nonspacing marks (`Mn`), format controls (`Cf` with bidi `BN`), and decompositions that reference neighboring musical code points. Any consumer generating ranges should preserve these distinctions.

Case mapping in this chunk is limited to Medefaidrin and Beria Erfe. Consumers must not extrapolate case behavior from `Lu`/`Ll` alone; the explicit simple case mapping fields are the authoritative per-record state.

## Unresolved Cross-Chunk References

The previous chunk contains the start of the Anatolian Hieroglyphs block before U+145CA, so full block coverage and any earlier block-level transition must be resolved there.

The next chunk contains the remainder of the Mayan numeral block after U+1D2E1, starting with subsequent Mayan numeral records.

Outlined Latin and outlined digit decompositions reference ASCII code points U+0041..U+005A and U+0030..U+0039, which are outside this chunk.

Derived properties for width, grapheme breaking, identifier-related behavior, and normalization exclusions are not fully inferable from this file alone; they must be reconciled with the adjacent UCD files in `sources/gcc/contrib/unicode/`.

Any final per-file report should merge this chunk with neighboring chunks before drawing conclusions about complete Unicode blocks, total generated ranges, or GCC table effects.


### chunk_ed701d9f98b8_0008 lines 34201-38729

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


### chunk_f06c9441e88b_0009 lines 38730-40575

# Chunk Research: chunk_f06c9441e88b_0009

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 38730-40575

## Scope

This chunk is the tail of GCC's vendored `UnicodeData.txt` input file. It contains 1,846 semicolon-delimited Unicode character records from code point `1F7B9` through the final assigned Unicode scalar sentinel `10FFFD`. The visible data covers supplemental symbols and pictographs, supplemental arrows, segmented digits, CJK ideograph extension range sentinels, CJK compatibility ideographs, tag characters, supplementary variation selectors, and the plane 15/16 private-use range sentinels.

This is data, not executable code. Its "APIs" are the UnicodeData field contract and the assumptions made by GCC's Unicode table generators when they parse this file.

## Data API

Each record follows the 15-field UnicodeData format:

`code;name;general_category;canonical_combining_class;bidi_class;decomposition;decimal;digit;numeric;bidi_mirrored;unicode_1_name;iso_comment;uppercase;lowercase;titlecase`

Visible category and bidi-class distribution:

- General categories: `So` 926 records, `Lo` 560 records, `Mn` 240 records, `Cf` 97 records, `Nd` 10 records, `Sm` 9 records, and `Co` 4 range-sentinel records.
- Bidi classes: `ON` 935 records, `L` 564 records, `NSM` 240 records, `BN` 97 records, and `EN` 10 records.
- Canonical combining class is `0` for all records in this chunk, including the variation selectors.
- Case mapping fields are empty throughout this chunk.
- Most records have no numeric value. The segmented digits `1FBF0..1FBF9` are `Nd`, bidi `EN`, have decimal/digit/numeric values `0..9`, and compatibility decompositions `<font> 0030` through `<font> 0039`.
- The CJK compatibility ideographs `2F800..2FA1D` are `Lo`, bidi `L`, and mostly carry canonical decomposition mappings to unified CJK code points. One visible record, `2F890`, also has numeric value `9`.

Important range-sentinel APIs in this chunk:

- `20000..<2A6DF>` CJK Ideograph Extension B.
- `2A700..<2B73F>` CJK Ideograph Extension C.
- `2B740..<2B81D>` CJK Ideograph Extension D.
- `2B820..<2CEAD>` CJK Ideograph Extension E.
- `2CEB0..<2EBE0>` CJK Ideograph Extension F.
- `2EBF0..<2EE5D>` CJK Ideograph Extension I.
- `30000..<3134A>` CJK Ideograph Extension G.
- `31350..<323AF>` CJK Ideograph Extension H.
- `323B0..<33479>` CJK Ideograph Extension J.
- `F0000..<FFFFD>` Plane 15 Private Use.
- `100000..<10FFFD>` Plane 16 Private Use.

## Control Flow

There is no in-file control flow. Downstream control flow is parser-driven:

- `contrib/unicode/from_glibc/unicode_utils.py` reads every `UnicodeData.txt` line, validates the 15-field layout, ignores surrogate ranges, expands `*, First>`/`*, Last>` pairs into per-code-point attributes, and stores fields such as category, bidi class, decomposition, numeric value, and case mappings.
- `contrib/unicode/from_glibc/utf8_gen.py` also detects non-surrogate `First`/`Last` pairs. For this chunk, CJK extension and private-use pairs are converted into generated UTF-8 charmap ranges rather than individual literal rows.
- `libcpp/makeucnid.cc` reads the combining class and canonical decomposition fields from `UnicodeData.txt`. It skips compatibility decompositions beginning with `<`, so the segmented digit `<font>` mappings are ignored for identifier normalization, while CJK compatibility ideograph canonical mappings remain relevant.
- `libcpp/makeuname2c.cc` reads names from `UnicodeData.txt` and has special handling for generated-name ranges. The CJK extension `First`/`Last` records in this chunk are part of that generated-name validation path.

## State And Generated Outputs

The chunk contributes persistent generated state indirectly:

- `libcpp/ucnid.h` receives normalization and identifier-related data derived partly from canonical decomposition and combining-class fields.
- `libcpp/uname2c.h` receives name-to-codepoint lookup data and generated-name range support for CJK ideographs.
- `libcpp/generated_cpp_wcwidth.h` is generated through the GCC/glibc Unicode pipeline and depends on category/range data for printable and width behavior.
- libstdc++ Unicode tables are not generated directly from this `UnicodeData.txt` file in the visible script, but this file must remain version-consistent with adjacent Unicode data files such as `DerivedGeneralCategory.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `DerivedCoreProperties.txt`, and `emoji-data.txt`.

The visible data also carries state-like classification effects:

- `Cf` tag characters `E0001` and `E0020..E007F` are format controls with bidi `BN`.
- `Mn` variation selectors `E0100..E01EF` are nonspacing marks with bidi `NSM`; these affect combining/width logic in consumers that use general category directly.
- `Co` private-use records are only range sentinels here, but downstream range expansion treats their interior code points as assigned private-use scalars.

## Dependencies

The chunk depends on UnicodeData format stability and on consumers preserving field positions exactly. Empty fields are significant and cannot be collapsed.

Local repo consumers and related files include:

- `sources/gcc/contrib/unicode/README`, which documents the Unicode update workflow and generated outputs.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which parses `UnicodeData.txt` into `UNICODE_ATTRIBUTES`.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py`, which expands `First`/`Last` ranges for UTF-8 charmap and width generation.
- `sources/gcc/contrib/unicode/gen_wcwidth.py`, which wraps the glibc-derived logic for `generated_cpp_wcwidth.h`.
- `sources/gcc/libcpp/makeucnid.cc`, which consumes combining classes and canonical decompositions.
- `sources/gcc/libcpp/makeuname2c.cc`, which consumes names, aliases, and generated CJK-name ranges.
- Adjacent Unicode data files in the same directory, especially `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `NameAliases.txt`, `HangulSyllableType.txt`, and `DerivedGeneralCategory.txt`.

## Risks And Edge Cases

- Range sentinel correctness is critical. The `First` and `Last` records must have matching attributes after the name suffix is normalized; `unicode_utils.py` treats mismatches as a broken range. A missing or reordered endpoint would corrupt expansion for large CJK/private-use ranges.
- The chunk includes the highest Unicode scalar range endpoint, `10FFFD`. Consumers must keep codepoint storage and array bounds valid through `0x10FFFF`; `makeucnid.cc` and `makeuname2c.cc` explicitly reject code points above their `MAX_CODE_POINT`.
- The CJK compatibility ideograph region has hundreds of canonical decompositions. Consumers that skip all decomposition fields would lose compatibility normalization data; consumers that mistakenly skip only tagged decompositions must preserve the untagged CJK mappings.
- The segmented digits are non-ASCII `Nd` records with decimal values. The glibc-derived `is_digit` logic deliberately limits C/POSIX digit behavior to ASCII `0030..0039`, while other consumers may treat `Nd` more broadly. Regeneration changes here can therefore affect different tables differently.
- Variation selectors are `Mn` and `NSM` with combining class `0`. Width and combining logic that assumes all `Mn` are zero-width may classify this block through category rather than combining class.
- Tag characters are `Cf` and bidi `BN`; any table that escapes, hides, or treats format controls specially depends on this classification being synchronized with `DerivedGeneralCategory.txt` and `DerivedCoreProperties.txt`.
- `makeuname2c.cc` has a manually maintained `generated_ranges` table described by the README as requiring Unicode-standard updates. The CJK Extension G/H/J endpoints in this chunk must match that table's expectations or generation can fail.
- This file is vendored Unicode data. Manual edits to individual records risk making it inconsistent with other Unicode data files from the same standard version.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier supplemental symbols and pictographs before `1F7B9`; any complete account of the `1F300..1FAFF` width and pictograph ranges needs that context.
- Earlier chunks contain most BMP records, ASCII digits, core identifier characters, normalization examples, Hangul syllable ranges, and surrogate sentinels referenced by parser comments.
- The complete UnicodeData range-pair pattern begins before this chunk with earlier CJK and Hangul `First`/`Last` pairs; this chunk only shows CJK Extensions B-J and private-use plane pairs.
- The exact generated-name policy for CJK ranges is in `libcpp/makeuname2c.cc` and the Unicode standard tables referenced by the README, not in this data chunk.
- Final behavior depends on merge-time comparison with adjacent Unicode files, especially derived properties and East Asian width data, which are outside this oversized source file.

