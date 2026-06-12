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
