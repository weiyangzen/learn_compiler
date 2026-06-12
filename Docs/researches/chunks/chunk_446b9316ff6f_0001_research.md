# Chunk Research: chunk_446b9316ff6f_0001

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`
Line range: 1-3288

## Overview

This chunk is the first slice of GCC's checked-in Unicode Character Database file `DerivedCoreProperties-17.0.0.txt`, dated 2025-07-30. It contains the file header, Unicode copyright and documentation comments, and the beginning of the derived-property table data.

The visible range contains five complete derived property sections and one partial section:

- `Math`, generated from `Sm + Other_Math`, lines 12-259, 243 data rows, 2,322 code points.
- `Alphabetic`, generated from `Uppercase + Lowercase + Lt + Lm + Lo + Nl + Other_Alphabetic`, lines 263-1469, 1,202 data rows, 147,421 code points.
- `Lowercase`, lines 1473-2169, 692 data rows, 2,595 code points.
- `Uppercase`, lines 2173-2837, 660 data rows, 2,006 code points.
- `Cased`, lines 2841-3021, 175 data rows, 4,632 code points.
- `Case_Ignorable`, starting at line 3025 and continuing beyond this chunk; lines 3025-3288 include 258 visible data rows covering 1,278 visible code points.

The content is data, not executable source. Each non-comment row assigns a Unicode scalar value or inclusive range to a derived property using the UCD text format:

```text
code-or-range ; Property # General_Category [optional count] name-or-name-range
```

## APIs

No C, C++, Python, or shell APIs are defined in this chunk. The practical API is the stable Unicode data-file contract consumed by generator scripts.

Visible data-file interfaces:

- Header comments identify the data version as `DerivedCoreProperties-17.0.0.txt` and point consumers to Unicode Standard Annex #44 documentation.
- Section headers use `# Derived Property: <name>` and sometimes include aliases in parentheses, for example `Cased (Cased)` and `Case_Ignorable (CI)`.
- Generation comments document the source formula for some properties, notably `Math` and `Alphabetic`.
- Data rows expose a semicolon-delimited property field that parsers can match without relying on the trailing human-readable comment.
- Code point fields are uppercase hexadecimal and may be singleton values such as `002B` or inclusive ranges such as `0041..005A`.
- Total comments close complete sections with authoritative code point totals; the partial `Case_Ignorable` section has no visible total inside this chunk.

Local consumers visible outside the chunk include:

- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, whose `fill_derived_core_properties` function parses all matching `codepoint[.range] ; property` rows into `DERIVED_CORE_PROPERTIES`.
- `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py`, which reads `DerivedCoreProperties.txt` for later properties such as `InCB`; those sections are outside this chunk, but the parser expects this same file syntax.
- `sources/gcc/libcpp/makeucnid.cc`, which reads later `XID_Start` and `XID_Continue` rows from this file to generate identifier tables; those rows are not visible in this chunk.
- `sources/gcc/contrib/unicode/README`, which documents this file as one of the Unicode inputs used to regenerate GCC Unicode lookup tables.

## Control Flow

There is no executable control flow in the chunk. The ordering is declarative:

1. File-level metadata and license/documentation comments appear first.
2. Each property section begins with separator comments and a `# Derived Property:` header.
3. Rows for that property are listed in ascending code point order within the section.
4. Complete sections end with `# Total code points: ...`.
5. The next separator introduces the next property section.

Consumers typically stream the file line by line, skip comments and blank lines, parse range and property fields, and update generated tables. For this chunk, a parser that only cares about `XID_Start`, `XID_Continue`, `Default_Ignorable_Code_Point`, `Grapheme_Extend`, or `InCB` will mostly skip visible rows because those properties occur later in the file. A parser that collects all derived core properties will append `Math`, `Alphabetic`, `Lowercase`, `Uppercase`, `Cased`, and the visible prefix of `Case_Ignorable` to each code point's property set.

The chunk boundary falls inside the `Case_Ignorable` section. Any chunk-local consumer must treat line 3288 as a continuation point, not as a section terminator.

## State

The visible state is a large static mapping from Unicode code points to derived property names.

Complete visible property state:

- `Math` includes ASCII/operator symbols, arrows, mathematical alphanumerics, Arabic mathematical characters, and other math-related symbols. Its total is complete in this chunk.
- `Alphabetic` includes Latin letters at the start, many script ranges, CJK unified ideographs, Hangul syllables, and other alphabetic code points. Its complete visible total is 147,421 code points.
- `Lowercase` and `Uppercase` enumerate derived case properties across Latin, Greek, Cyrillic, Armenian, Georgian, mathematical alphabets, and other scripts.
- `Cased` combines cased code points and includes lowercase, uppercase, titlecase, and selected compatibility ranges; its complete visible total is 4,632 code points.

Partial visible property state:

- `Case_Ignorable` starts at line 3025 and includes modifier letters, combining marks, format controls, punctuation marks, variation-like marks, and script-specific vowel/diacritic marks through `A770 ; Case_Ignorable`.
- The visible prefix covers 1,278 code points but cannot be treated as the property total; the section's total appears later at line 3550.

The file-level state also encodes Unicode versioning. GCC's checked-in generated tables should be consistent with Unicode 17.0.0 data, so changing this data without regenerating dependent outputs can desynchronize compiler/library Unicode behavior.

## Dependencies

This chunk depends on the Unicode Character Database format and on the surrounding files in `sources/gcc/contrib/unicode/` for regeneration context:

- `UnicodeData.txt`, `PropList.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `NameAliases.txt`, `HangulSyllableType.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and `DerivedGeneralCategory.txt` are companion UCD inputs documented by the README.
- `unicode-license.txt` supplies the relevant Unicode license terms for checked-in data.
- `from_glibc/unicode_utils.py` and `from_glibc/utf8_gen.py` consume this file for glibc-compatible Unicode table generation.
- `gen_wcwidth.py` uses the glibc-derived Unicode processing path for GCC's `cpp_wcwidth` tables, although this chunk's direct role depends on which derived properties the glibc logic consults.
- `libcpp/makeucnid.cc` depends on later chunks of this same file for identifier classification.
- `gen_libstdcxx_unicode_data.py` depends on later chunks of this same file for grapheme and Indic conjunct-break related data used by libstdc++ Unicode internals.

The chunk itself has no includes, imports, macros, classes, functions, or runtime dependencies.

## Risks

- The chunk is authoritative generated data. Manual row edits can silently alter identifier, case, width, or Unicode-property behavior after regeneration.
- The file format is easy to parse loosely but hard to validate semantically; a malformed range, property spelling change, or missing semicolon could be skipped by permissive consumers and produce incomplete tables.
- Section totals are useful integrity checks. The complete sections in this chunk have totals, but the partial `Case_Ignorable` section must be validated only after combining later chunks.
- Some local parsers match exact property names. Alias comments like `(CI)` do not replace the semicolon property field `Case_Ignorable`.
- Range expansion is large, especially for `Alphabetic`; consumers that expand every scalar value need memory and time proportional to Unicode's full range.
- The chunk boundary is not a semantic boundary. Treating line 3288 as the end of `Case_Ignorable` would undercount and corrupt case-ignorable tables.
- Version skew is a practical risk: this file says Unicode 17.0.0, while generated headers and tests elsewhere must be regenerated in lockstep.

## Unresolved Cross-Chunk References

- The remainder of `Case_Ignorable` continues in chunk 2, with its complete total at line 3550.
- Later chunks contain case-mapping change properties, identifier properties (`ID_Start`, `ID_Continue`, `XID_Start`, `XID_Continue`), default-ignorable properties, grapheme properties, and Indic conjunct-break properties.
- `libcpp/makeucnid.cc` depends specifically on later `XID_Start` and `XID_Continue` sections, so this chunk alone cannot explain GCC identifier table generation.
- `gen_libstdcxx_unicode_data.py` reads later `Default_Ignorable_Code_Point`, `Grapheme_Extend`, and `InCB`-related sections, so this chunk alone cannot explain libstdc++ grapheme tables.
- Whole-file validation requires reconciling all five chunks against the final section totals and the Unicode 17.0.0 source data.
