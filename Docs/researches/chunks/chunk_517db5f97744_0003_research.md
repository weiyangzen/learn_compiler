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
