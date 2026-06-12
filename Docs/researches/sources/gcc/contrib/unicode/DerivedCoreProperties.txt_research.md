# Research: sources/gcc/contrib/unicode/DerivedCoreProperties.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_446b9316ff6f_0001: lines 1-3288
- chunk_9c9d0d32f5e7_0002: lines 3289-6204
- chunk_ee40ce57a779_0003: lines 6205-9376
- chunk_fb1aa6d80292_0004: lines 9377-12532
- chunk_fccf9eefd2c2_0005: lines 12533-13601

## Synthesized Findings

### chunk_446b9316ff6f_0001 lines 1-3288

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


### chunk_9c9d0d32f5e7_0002 lines 3289-6204

# Chunk Research: chunk_9c9d0d32f5e7_0002

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`  
Line range: 3289-6204

## Scope And Role

This chunk is a middle slice of Unicode `DerivedCoreProperties-17.0.0.txt`, dated 2025-07-30. The file is data, not executable source: each non-comment record maps a Unicode code point or inclusive code point range to one derived core property, with a trailing general category and character-name comment.

The chunk starts inside the `Case_Ignorable (CI)` property, contains four complete case-change stability properties, and ends inside `Changes_When_Casemapped (CWCM)`.

Visible property coverage:

- `Case_Ignorable`: tail only, lines 3289-3550, ending with total `2794` code points for the full property.
- `Changes_When_Lowercased (CWL)`: complete visible block, lines 3554-4179, total `1488` code points.
- `Changes_When_Uppercased (CWU)`: complete visible block, lines 4183-4824, total `1580` code points.
- `Changes_When_Titlecased (CWT)`: complete visible block, lines 4828-5468, total `1507` code points.
- `Changes_When_Casefolded (CWCF)`: complete visible block, lines 5472-6109, total `1561` code points.
- `Changes_When_Casemapped (CWCM)`: head only, lines 6113-6204 in this chunk.

## APIs And Data Format

No functions, classes, macros, or callable APIs are defined in this chunk. The effective interface is the Unicode Character Database text format consumed by table generators or parsers.

Records use this shape:

```text
<code-point-or-range> ; <property> # <general-category> [optional-count] <character name range>
```

Examples visible in this chunk include singleton records such as `00B5 ; Changes_When_Uppercased`, ranges such as `0041..005A ; Changes_When_Lowercased`, and supplementary-plane ranges such as `1E900..1E921 ; Changes_When_Casefolded`.

The comments are semantically useful for audits but should not be parsed as the primary source of truth. A robust consumer should parse the hexadecimal range before `;` and the property token after `;`, while treating `# ...` as annotation.

## Control Flow

There is no runtime control flow. Logical flow is section-based:

1. The chunk resumes the sorted list of `Case_Ignorable` ranges at `309B..309C`.
2. A `# Total code points: 2794` line closes the full `Case_Ignorable` section.
3. Four complete derived-property sections follow, each introduced by `# Derived Property:` comments and closed by a total count.
4. The `Changes_When_Casemapped` section starts with definition comments and records through `24B6..24E9`, then continues in the next chunk.

Within each property block, records are monotonically ordered by code point. The case-change blocks are generated from Unicode default case algorithms over normalized forms:

- `CWL`: true when `toLowercase(toNFD(X)) != toNFD(X)`.
- `CWU`: true when `toUppercase(toNFD(X)) != toNFD(X)`.
- `CWT`: true when `toTitlecase(toNFD(X)) != toNFD(X)`.
- `CWCF`: true when `toCasefold(toNFD(X)) != toNFD(X)`.
- `CWCM`: true when `CWL(X)`, `CWT(X)`, or `CWU(X)` is true.

## State

This chunk contributes immutable Unicode property state. There is no local mutable state, but the data defines sets that downstream compiler or Unicode tooling may turn into lookup tables.

Important visible state:

- The `Case_Ignorable` tail covers combining marks, modifier letters/symbols, format controls, punctuation, variation selectors, musical/signwriting marks, and many script-specific combining signs. Visible general categories are `Cf`, `Lm`, `Me`, `Mn`, `Po`, and `Sk`.
- `Changes_When_Lowercased` is mostly cased letters that lower-case differently, including Latin, Greek, Cyrillic, Armenian, Georgian, Cherokee, fullwidth Latin, Deseret, Osage, Vithkuqi, Old Hungarian, Garay, Warang Citi, Medefaidrin, Beria Erfe, and Adlam capitals. It also includes special non-`L&` records such as Roman numerals and circled Latin capitals.
- `Changes_When_Uppercased` and `Changes_When_Titlecased` are mostly lowercase or titlecase-sensitive letters, with notable records for `MICRO SIGN`, `LATIN SMALL LETTER SHARP S`, Greek combining ypogegrammeni, Roman numerals, circled Latin letters, fullwidth lowercase Latin, and lowercase forms in supplementary scripts.
- `Changes_When_Casefolded` is heavily aligned with uppercase and compatibility-sensitive casing data. It includes `MICRO SIGN`, `LATIN SMALL LETTER SHARP S`, Greek ypogegrammeni, Kelvin/Angstrom/Ohm-style compatibility letters, Roman numerals, circled capitals, Cherokee small letters, Latin ligatures, Armenian ligatures, and supplementary script capitals.
- The visible head of `Changes_When_Casemapped` is the union-style cased set for ASCII Latin, Latin-1, extended Latin, Greek, Cyrillic, Armenian, Georgian, Cherokee, Roman numerals, and circled Latin letters up to `24B6..24E9`.

## Dependencies

This chunk depends on the Unicode Character Database and Unicode Standard Annex #44 conventions identified in the file header. The property definitions reference Unicode default case algorithms and normalized forms, so consumers must agree with Unicode 17.0.0 case mapping, case folding, general category, and NFD data.

Downstream dependencies implied by the format:

- Parsers need support for hexadecimal scalar values above the Basic Multilingual Plane, including five- and six-digit code points.
- Range expansion must be inclusive for `A..B` records.
- Section totals are validation checks for whole property blocks. They cannot validate partial chunk totals when a chunk starts or ends mid-section.
- `CWCM` depends conceptually on `CWL`, `CWT`, and `CWU`; this chunk contains complete data for those source properties but only a partial `CWCM` block.

## Risks And Edge Cases

- The chunk starts mid-`Case_Ignorable`; treating line 3289 as the beginning of that property would omit earlier case-ignorable records.
- The chunk ends mid-`Changes_When_Casemapped`; the visible `CWCM` records are only the beginning of the property and do not include later scripts or the section total.
- The `# Total code points` lines apply to complete property sections in the source file, not to this chunk's visible subset. This is especially important for `Case_Ignorable`, where only the tail is visible.
- Some properties include records outside ordinary cased-letter categories, such as `Mn`, `Nl`, and `So`. A consumer that filters only `L&` would silently lose valid derived-property members.
- Several records represent compatibility or multi-code-point case behavior, including ligatures, Greek ypogegrammeni/prosgegrammeni, Roman numerals, circled Latin letters, and fullwidth forms. These should not be inferred from simple ASCII case deltas.
- The property names are long and similar. Confusing `Changes_When_Casefolded` with `Changes_When_Casemapped` would produce different lookup semantics: case folding stability is not the same as the union of lower/title/upper mapping changes.
- Comments contain names and category hints, but generated tooling should not depend on character names for behavior.

## Unresolved Cross-Chunk References

- The beginning of `Case_Ignorable`, including its header, definition comments, and records before `309B..309C`, is in an earlier chunk.
- The remainder of `Changes_When_Casemapped` after `24B6..24E9`, including its total code point count, is in a later chunk.
- Later properties after `CWCM` are outside this range, so whole-file consumers still need subsequent chunks to understand the remaining derived core properties.
- Any GCC-specific consumer or generator that reads this Unicode data is not visible in this source-file chunk; integration behavior must be resolved elsewhere in the repository.


### chunk_ee40ce57a779_0003 lines 6205-9376

# Chunk Research: chunk_ee40ce57a779_0003

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`
Line range: 6205-9376

## Scope

This chunk is generated Unicode Character Database data from `DerivedCoreProperties-17.0.0.txt`, not executable compiler logic. It contains semicolon-delimited code point range records grouped by derived property. Each data record has the form `codepoint[..codepoint] ; Property # General_Category [count] Character name[..name]`.

The requested range crosses several property sections:

- Lines 6205-6251: tail of `Changes_When_Casemapped`, ending the section with `# Total code points: 3037`.
- Lines 6255-7041: complete `ID_Start` section, with 776 visible range records and `# Total code points: 145916`.
- Lines 7045-8474: complete `ID_Continue` section, with 1418 visible range records and `# Total code points: 149240`.
- Lines 8478-9265: complete `XID_Start` section, with 779 visible range records and `# Total code points: 145893`.
- Lines 9269-9376: beginning of `XID_Continue`, with 101 visible range records covering 2023 code points through `093B`; the section continues after this chunk.

## APIs and Data Format

No functions, classes, macros, or exported symbols are defined in this chunk. The effective API is the stable Unicode data-file format consumed by generator scripts and tools.

Visible properties:

- `Changes_When_Casemapped`: the chunk only includes the high-code-point tail, from `2C00..2C70` through `1E900..1E943`. These entries mark characters whose value changes under Unicode case mapping. The visible tail includes Glagolitic, Coptic, Georgian, Cyrillic, Latin extended, Cherokee, fullwidth Latin, Deseret, Osage, Vithkuqi, Old Hungarian, Garay, Warang Citi, Medefaidrin, Beria Erfe, and Adlam ranges.
- `ID_Start`: declares characters that can start an identifier. Its header says it is generated from `Lu + Ll + Lt + Lm + Lo + Nl`, plus `Other_ID_Start`, minus `Pattern_Syntax` and `Pattern_White_Space`. The data starts at ASCII letters and runs through modern high-plane ranges, including CJK unified ideograph blocks up to `31350..33479`.
- `ID_Continue`: declares characters that can continue an identifier. Its header says it is generated from `ID_Start`, plus `Mn + Mc + Nd + Pc`, plus `Other_ID_Continue`, minus `Pattern_Syntax` and `Pattern_White_Space`. Compared with `ID_Start`, it adds digits, combining marks, connector punctuation such as low line, and other continuation-only characters.
- `XID_Start`: normalized identifier-start data derived from `ID_Start` for NFKx closure, as described by the section comments referencing UAX #15 and UAX #31. It does not remove non-NFKx characters; it ensures identifier validity is preserved after normalization.
- `XID_Continue`: normalized identifier-continue data derived from modified `ID_Continue` for NFKx closure. Only the first part is visible in this chunk, from ASCII digits and letters through early Devanagari vowel-sign records.

## Control Flow

There is no runtime control flow. Consumers process this file linearly:

1. Ignore comments, blank lines, and separator lines.
2. Parse a hexadecimal scalar value or inclusive range.
3. Parse the property name after `;`.
4. Apply the range to a table, bitset, interval list, or generated source representation for that property.

Section order matters to simple streaming readers only insofar as each line carries its own property name. The visible records are sorted by code point within each property section. `ID_Start`, `ID_Continue`, and `XID_Start` are complete sections in this chunk, but `Changes_When_Casemapped` begins before the chunk and `XID_Continue` continues after it.

## State and Invariants

All state is declarative, immutable Unicode property state.

- Ranges are inclusive. A single code point line is equivalent to a one-element range.
- The bracketed count in comments is informational but should match the inclusive range length when present.
- Total-code-point comments are section-level checksums for the full property section, not per-chunk totals.
- `ID_Continue` depends conceptually on `ID_Start`, so edits to `ID_Start` without regenerated `ID_Continue` would make the file internally inconsistent.
- `XID_Start` and `XID_Continue` are normalization-closure variants; consumers that implement language identifier rules usually want the `XID_*` properties rather than raw `ID_*`.
- This file is Unicode 17.0.0 data, dated 2025-07-30 in the file header. Generated downstream tables must stay in sync with that Unicode version.

## Dependencies

Visible textual dependencies include Unicode Standard Annex references:

- UAX #31 for identifier syntax and the meaning of `ID_Start`, `ID_Continue`, `XID_Start`, and `XID_Continue`.
- UAX #15 for the NFKx normalization-closure notes on `XID_Start` and `XID_Continue`.
- Other UCD inputs named in section formulas: general categories `Lu`, `Ll`, `Lt`, `Lm`, `Lo`, `Nl`, `Mn`, `Mc`, `Nd`, `Pc`, plus `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, and `Pattern_White_Space`.

Repository consumers visible outside this chunk include:

- `sources/gcc/libcpp/makeucnid.cc`, whose `read_derivedcore` parser reads `DerivedCoreProperties.txt` and uses only `XID_Start` and `XID_Continue` records to set C++23 identifier flags for non-ASCII code points.
- `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py`, which reads `DerivedCoreProperties.txt` for `InCB` records; those records are outside this chunk.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which parses the file into a per-code-point property dictionary and can use properties such as case-related derived properties.

## Risks

- Treating the chunk as standalone data would be wrong: it starts inside `Changes_When_Casemapped` and ends inside `XID_Continue`.
- A parser that assumes only one property per chunk or only complete sections would mishandle this range.
- Downstream GCC identifier behavior depends on exact `XID_Start` and `XID_Continue` ranges. Dropping or shifting a range can allow invalid identifiers or reject valid Unicode identifiers.
- `libcpp/makeucnid.cc` skips code points below `0x80` before setting flags, so ASCII records in the `XID_*` sections are intentionally present in the Unicode data but may be ignored by that specific consumer.
- The line comments include names, general categories, and counts. They are not needed by many parsers, but changing them can still break scripts that expect the standard UCD text format or use comments for validation.
- The file includes very large CJK ranges. Expanding them naively into individual code points can be memory-expensive unless the consumer is designed for it.

## Unresolved Cross-Chunk References

- The beginning and formula header for `Changes_When_Casemapped` are before line 6205.
- The remainder and total-code-point line for `XID_Continue` are after line 9376.
- The `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, and `Pattern_White_Space` source properties named in the formulas come from other UCD data sections or files, not from this chunk alone.
- Runtime use of the generated identifier tables is outside this data file; this chunk only supplies source ranges for later table generation.


### chunk_fb1aa6d80292_0004 lines 9377-12532

# Chunk Research: chunk_fb1aa6d80292_0004

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`
Line range: 9377-12532

## Scope

This chunk is a contiguous slice of a Unicode Character Database derived-property text file used by GCC's Unicode tooling. It is not executable source, but it exposes machine-readable property tables through a stable text format:

`<code point or range> ; <property> # <general category> [optional count] <character name range>`

The chunk starts mid-section in `XID_Continue`, beginning at `093C ; XID_Continue` for Devanagari, continues through the end of `XID_Continue`, contains all visible records for `Default_Ignorable_Code_Point` and `Grapheme_Extend`, and then enters the early/mid portion of `Grapheme_Base` through `111DD..111DF ; Grapheme_Base`.

## APIs And Data Contracts

- `XID_Continue`: identifier-continuation ranges for normalized identifier syntax. This chunk covers Devanagari onward through the full high-plane tail, ending with variation selectors `E0100..E01EF` and a section total of `149221` code points.
- `Default_Ignorable_Code_Point`: default-ignorable ranges, generated from other default-ignorable data, format characters, variation selectors, and exclusions. The in-file comment states that DICP has no general stability guarantee, but its values interact with `XID_Continue` and `NFKC_CF`, which do have stability constraints.
- `Grapheme_Extend`: ranges generated from `Me + Mn + Other_Grapheme_Extend`; this chunk includes the full table and total `2232` code points.
- `Grapheme_Base`: ranges generated from all code points minus controls, formats, surrogates, private-use, unassigned, line/paragraph separators, and `Grapheme_Extend`. This chunk starts the section and covers `0020` through `111DD..111DF`, with the remainder continuing after this chunk.

Consumers of this file likely treat property names (`XID_Continue`, `Default_Ignorable_Code_Point`, `Grapheme_Extend`, `Grapheme_Base`), code point ranges, general-category comments, and section boundaries as the effective API. The human-readable names and `[count]` fields are comments, but they are useful integrity checks for parsers and generators.

## Control Flow And Structure

Control flow is represented by ordered sections rather than functions:

- The chunk enters inside the `XID_Continue` table at line 9377. Earlier `XID_Continue` records are outside this chunk, so this chunk cannot alone define the property.
- `XID_Continue` proceeds monotonically by code point, covering Indic scripts, Southeast Asian scripts, CJK blocks, presentation forms, supplementary-plane scripts, mathematical alphanumerics, signwriting combining marks, modern script additions, CJK extensions, and variation selectors.
- A `# Total code points: 149221` line closes `XID_Continue`, followed by a separator and the `Default_Ignorable_Code_Point` header.
- `Default_Ignorable_Code_Point` is short and complete in this chunk. Its header documents the derivation formula and important exclusions.
- `Grapheme_Extend` is also complete in this chunk. It begins with combining marks at `0300..036F`, includes script-specific vowel/virama/tone marks, variation selectors, tag characters, and supplementary combining marks, then closes with `# Total code points: 2232`.
- `Grapheme_Base` starts at line 11183 and continues past the chunk end. It proceeds from ASCII printable characters through many BMP and early supplementary ranges. The chunk ends while still inside `Grapheme_Base`.

The section ordering matters to consumers that stream the file: a parser must reset the active property at each `# Derived Property:` header and must not infer that chunk-local starts or ends align with complete properties.

## State And Invariants

- Records are sorted by ascending code point inside each property section.
- Ranges are inclusive and use uppercase hexadecimal code points.
- Property membership is positive-only: absence from a section means no membership in that property unless another derived rule elsewhere says otherwise.
- Totals are declared per full property section, not per chunk. `XID_Continue`, `Default_Ignorable_Code_Point`, and `Grapheme_Extend` totals are visible and can be checked within or with neighboring chunks; `Grapheme_Base` total is outside this chunk.
- `Default_Ignorable_Code_Point` includes reserved code point ranges such as `2065`, `FFF0..FFF8`, and tag-plane reserved ranges, so parsers must not assume every listed item has an assigned character name.
- Some code points appear in multiple properties in this chunk. For example, variation selectors are both `XID_Continue` and default ignorable/grapheme-extending, and many combining marks are both `XID_Continue` and `Grapheme_Extend`. Consumers must model properties as independent sets, not mutually exclusive classes.

## Dependencies

- Upstream Unicode Character Database generation rules supply the source data and derived-property formulas.
- `XID_Continue` depends on Unicode identifier derivation and normalization stability rules.
- `Default_Ignorable_Code_Point` depends on `Other_Default_Ignorable_Code_Point`, `Cf`, `Variation_Selector`, `White_Space`, Egyptian hieroglyph format exclusions, interlinear annotation exclusions, and `Prepended_Concatenation_Mark`.
- `Grapheme_Extend` depends on general categories `Me` and `Mn` plus `Other_Grapheme_Extend`.
- `Grapheme_Base` depends on the complement of excluded general categories and the complete `Grapheme_Extend` set.
- GCC-side consumers are outside this chunk, but any table generator must preserve exact property spellings and range syntax.

## Risks

- Chunk boundary risk: line 9377 begins mid-`XID_Continue`; line 12532 ends mid-`Grapheme_Base`. Merging must not treat this chunk as a complete file or complete property list.
- Parser risk: comments contain spaces, optional `[count]` annotations, and reserved-code-point pseudo names. Robust parsing should split on `;` and `#`, not fixed columns.
- Semantic risk: `Default_Ignorable_Code_Point` explicitly interacts with `XID_Continue` and `NFKC_CF`; changing listed values without coordinated normalization exceptions can break identifier stability.
- Version drift risk: newly added scripts in this chunk, such as Garay, Tulu-Tigalari, Sunuwar, Gurung Khema, Kirat Rai, Beria Erfe, Ol Onal, and Tai Yo, indicate the file tracks a recent Unicode version. GCC regeneration must use matching upstream Unicode data to avoid silent mismatches.
- Set-overlap risk: treating `Grapheme_Base` and `Grapheme_Extend` as the only grapheme-related classifications may be insufficient for full text segmentation; this file supplies derived properties, not the complete grapheme cluster algorithm.

## Unresolved Cross-Chunk References

- The `XID_Continue` section begins before line 9377; earlier ranges, the section header, and derivation comments are in a prior chunk.
- The `Grapheme_Base` section continues beyond line 12532; its remaining ranges and `# Total code points: 157494` are in a later chunk.
- The file-level header, Unicode version metadata, and any generator provenance are outside this chunk.
- Actual GCC consumers or scripts that read `DerivedCoreProperties.txt` are not visible here; integration behavior must be resolved from adjacent source files or higher-level per-file research.


### chunk_fccf9eefd2c2_0005 lines 12533-13601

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

