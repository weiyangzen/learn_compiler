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
