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
