# Chunk Research: chunk_c64b332d8614_0005

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 12681-15693

## Scope

This chunk is a contiguous slice of GCC's vendored Unicode Character Database normalization-derived properties. It is not executable source; its effective API is the machine-readable text table format consumed by Unicode table generators or parsers:

`<code point or range> ; <property>[; <mapping>] # <general category> [optional count] <character name range>`

The chunk starts mid-`NFKC_Simple_Casefold (NFKC_SCF)` at `FDB9 ; NFKC_SCF; 0645 062E 064A`, continues through the end of that property, includes its visible total `# Total code points: 10545`, then begins `Changes_When_NFKC_Casefolded (CWKCF)` and ends mid-section at `1E02 ; Changes_When_NFKC_Casefolded`.

## APIs And Data Contracts

- `NFKC_SCF`: maps individual code points or ranges to their NFKC simple casefold result. This chunk includes 2662 visible data records for this property. Mapping payloads may be empty for removed default-ignorable/reserved code points, one code point for simple folds and compatibility folds, or multiple code points for ligatures and compatibility decompositions.
- `Changes_When_NFKC_Casefolded`: marks code points whose full NFKC casefold result is not identical to the source code point. This chunk includes the first 342 visible records for the property, from ASCII capital letters through early Latin Extended Additional entries.
- Omitted `NFKC_SCF` records are semantically identity mappings, per the section header before this chunk. This chunk must therefore be combined with the surrounding file metadata rather than interpreted as an exhaustive list of unchanged characters.
- Comments carry general category, optional range count, and Unicode character names. They are not the normalized value, but they are useful for audit and generator validation.

## Control Flow And Structure

Control flow is represented by ordered data sections rather than functions:

- Lines 12681-15342 continue and finish the `NFKC_SCF` table. The chunk begins in Arabic presentation-form ligature mappings, then proceeds through vertical/small/fullwidth compatibility forms, halfwidth Katakana and Hangul Jamo compatibility mappings, enclosed and squared compatibility symbols, phonetic modifier mappings, supplementary script case mappings, mathematical alphabets, Arabic mathematical alphabets, enclosed alphanumerics, CJK compatibility ideographs, tags, variation selectors, and reserved tag-plane ranges.
- Lines 15344-15350 close `NFKC_SCF` and introduce `Changes_When_NFKC_Casefolded`. The visible total applies to the complete `NFKC_SCF` property, not just this chunk.
- Lines 15352-15693 start the `Changes_When_NFKC_Casefolded` table. The visible records cover code points changed by case folding, compatibility normalization, or default-ignorable removal, including Latin capitals, spacing accents, superscripts, fractions, Greek and Cyrillic capitals, presentation/compatibility letters, combining marks, and selected Indic/Tibetan/Georgian/phonetic ranges.

A streaming consumer must detect the property transition at line 15348 and reset parsing state. `NFKC_SCF` has a three-field data shape before the comment, while `Changes_When_NFKC_Casefolded` has a two-field property-membership shape.

## State And Invariants

- Records are sorted by ascending code point within each property section.
- Ranges are inclusive and use uppercase hexadecimal code points.
- `NFKC_SCF` mappings may reduce a code point to no output, one code point, or a sequence. Empty mappings in this chunk include variation selectors, `FEFF`, shorthand format controls, language tag controls, and reserved tag/variation-selector code point ranges.
- Several mappings deliberately fold capital or styled characters to lowercase base forms. Examples include fullwidth Latin capitals mapping to ASCII lowercase and mathematical Latin/Greek styled letters mapping to their simple folded base equivalents.
- Some compatibility mappings expand to visible ASCII or base-character sequences, such as Arabic ligatures with spaces, vertical/small punctuation, parenthesized letters, enclosed alphanumerics, and fraction-like or squared forms.
- `Changes_When_NFKC_Casefolded` is a derived membership set. It overlaps conceptually with `NFKC_SCF` records but does not carry the replacement mapping in this section.
- Full section totals are not chunk-local counts. This slice contains 3004 data records total: 2662 `NFKC_SCF` records and 342 `Changes_When_NFKC_Casefolded` records.

## Dependencies

- The file depends on upstream Unicode Character Database data for normalization, compatibility decomposition, case folding, default-ignorable code points, general categories, assigned names, and reserved-code-point ranges.
- The `NFKC_SCF` section depends on the Unicode-defined algorithm described immediately before the section: apply NFKC, simple case folding, and removal of default-ignorable code points repeatedly until stable.
- String consumers depend on the warning in the section header outside the chunk-local data: applying this mapping to strings requires NFC after per-character mapping because characters can interact across code point boundaries.
- `Changes_When_NFKC_Casefolded` depends on the full `NFKC_Casefold(cp)` result, not only the simple mapping column visible in `NFKC_SCF`.
- GCC-side consumers are outside this chunk. Any generator must preserve exact property names (`NFKC_SCF`, `Changes_When_NFKC_Casefolded`), optional mapping columns, blank mapping semantics, and range syntax.

## Risks

- Chunk boundary risk: line 12681 starts inside `NFKC_SCF`; earlier mappings, the section header, `@missing` rule, and construction comments are in a prior chunk. Line 15693 ends inside `Changes_When_NFKC_Casefolded`; the rest of that property and its total are later.
- Parser risk: the two properties use different row shapes. A parser that always expects a mapping field after the property will misread `Changes_When_NFKC_Casefolded`.
- Empty-mapping risk: blank `NFKC_SCF` mappings are significant removals, not parse failures. This matters for default ignorables, tag controls, variation selectors, and reserved ranges.
- String-normalization risk: applying `NFKC_SCF` per scalar without a final NFC pass can produce incorrect string results where mapped characters interact with neighboring combining marks.
- Version-drift risk: this slice includes recently added scripts and ranges such as Garay, Beria Erfe, modern Cyrillic modifier letters, and large reserved tag-plane blocks. Regenerating with a mismatched Unicode version can silently change identifier and loose-matching behavior.
- Comment-format risk: some comments use optional counts, compact category/name spacing, or names for reserved ranges. Robust parsers should split records on `;` and `#`, not fixed columns.

## Unresolved Cross-Chunk References

- The beginning of `NFKC_SCF`, including lines 9185-12680, its full construction comments, `@missing` identity rule, and earlier mappings, is outside this chunk.
- The remainder of `Changes_When_NFKC_Casefolded`, including lines 15694-16366 and its `# Total code points: 10583`, is outside this chunk.
- The preceding `NFKC_Casefold (NFKC_CF)` property is outside this chunk but is needed to relate `Changes_When_NFKC_Casefolded` back to the full casefold mapping rather than only the simple casefold table.
- Actual GCC consumers, generation scripts, and any tests that validate `DerivedNormalizationProps.txt` are not visible in this chunk and must be researched elsewhere.
