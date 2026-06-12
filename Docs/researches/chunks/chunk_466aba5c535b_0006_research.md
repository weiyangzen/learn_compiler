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
