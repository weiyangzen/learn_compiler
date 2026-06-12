# Chunk Research: chunk_1f1e95d3c930_0004

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`  
Line range: 9590-12680

## Scope And Role

This chunk is a data-only slice of Unicode `DerivedNormalizationProps-17.0.0.txt`, dated 2025-01-27 in the file header. The visible lines are entirely inside the `NFKC_Simple_Casefold (NFKC_SCF)` derived-property section, which starts earlier at line 9185 and declares an `@missing` default of `<code point>` at line 9193. That default means code points not explicitly listed in this section map to themselves for NFKC simple case folding.

The chunk contains 3,091 `NFKC_SCF` records. It starts at `046A ; NFKC_SCF; 046B` for Cyrillic capital big yus and ends at `FDB8 ; NFKC_SCF; 0646 062C 062D` for an Arabic presentation ligature. It covers parts of the Cyrillic, Armenian, Indic, Tibetan, Georgian, Cherokee, compatibility-symbol, enclosed/parenthesized, CJK compatibility, alphabetic-presentation, and Arabic-presentation regions.

## APIs And Data Format

The "API" exposed by this chunk is the Unicode text-table record format:

- Field 1 is a code point or inclusive range, such as `046A` or `2000..200A`.
- Field 2 is always `NFKC_SCF` in this chunk.
- Field 3 is the simple NFKC case-fold mapping, represented as zero or more hexadecimal code points.
- The trailing comment gives general category, optional range count, and Unicode character names.

Visible records include 3,006 singleton records and 85 range records. Most records have non-empty mappings, but 12 visible records map to an empty sequence, including formatting controls and fillers such as `061C`, `115F..1160`, `17B4..17B5`, `180B..180D`, `180E`, `180F`, `200B..200F`, `202A..202E`, `2060..2064`, `2065`, `2066..206F`, and `3164`.

The mapping field is not limited to one target code point. Examples visible in this chunk include one-code-point case folds, compatibility decompositions to ASCII or Greek letters, and multi-code-point decompositions for presentation forms and ligatures. Arabic presentation forms near the end commonly map to sequences of base Arabic letters and combining marks.

## Data Coverage

Major visible mapping families:

- Cyrillic and Armenian uppercase letters mapped to lowercase or compatibility forms from lines 9590-9723.
- Arabic letter mark and Arabic high-hamza letters around lines 9724-9728.
- Indic, Thai, Lao, and Tibetan canonical/compatibility decompositions around lines 9729-9771.
- Georgian capital and Mtavruli letters mapped to Georgian lowercase forms around lines 9772-9891.
- Hangul, Khmer, Mongolian, and format-control records with empty mappings around lines 9813-9823 and 10225-10246.
- Combining Greek/Cyrillic historic forms and phonetic/modifier symbols mapped to lowercase or base letters through the middle of the chunk.
- Compatibility symbols, Roman numerals, circled/enclosed forms, mathematical symbols, and CJK compatibility ideographs mapped to normalized scalar values or short sequences.
- Alphabetic presentation forms and Arabic presentation forms from about line 12174 onward, including many range records for contextual Arabic forms and many singleton Arabic ligatures.

Visible general categories are broad: `Lo` and `L&` dominate, with additional `So`, `No`, `Lm`, `Mn`, `Cf`, punctuation, symbol, separator, and reserved-category records. The visible table is therefore not only case data; it also encodes compatibility folding and removal of default-ignorable characters for NFKC simple case folding.

## Control Flow

There is no executable control flow in this chunk. Consumers process it as ordered text records:

1. Ignore comments and blank text after `#`.
2. Parse the code point or range in field 1.
3. Select rows whose property field is `NFKC_SCF`.
4. Parse field 3 as a possibly empty sequence of hexadecimal code points.
5. Apply the file-level `@missing` rule for unlisted code points.

The ordering is ascending by source code point and is part of the generated Unicode data shape. Parsers that assume sorted non-overlapping ranges rely on this ordering across chunk boundaries.

## State

This chunk has no mutable state, declarations, or generated C/C++ symbols. Its state is the static Unicode property table content. The important stateful interpretation is external: a consumer must combine these rows with the earlier section header and `@missing` default, and with rows before and after this range, to construct the full `NFKC_SCF` mapping table.

Because records with empty mapping fields are meaningful, an empty third field must not be treated as a missing parse value or as identity. Identity is supplied only by the section's `@missing` rule for code points not explicitly listed.

## Dependencies

This data file is vendored under `sources/gcc/contrib/unicode/` with other Unicode input files. The directory README states that these files are distributed by the Unicode Consortium and are used to reproducibly generate GCC Unicode tables.

Visible in-tree consumers include:

- `sources/gcc/libcpp/makeucnid.cc`, invoked with `UnicodeData.txt`, `DerivedNormalizationProps.txt`, and `DerivedCoreProperties.txt` to generate `libcpp/ucnid.h`. Its parser reads this file but only acts on `NFC_QC; N`, `NFKC_QC; N`, and `NFC_QC; M` rows, so the `NFKC_SCF` records in this chunk are skipped by that specific consumer.
- `sources/gcc/gcc/rust/util/make-rust-unicode.py`, invoked with the same normalization-props file for Rust Unicode data generation. Its visible parser uses `Full_Composition_Exclusion` and `NFC_QC` rows, not `NFKC_SCF`, so this chunk is also passive for that script as currently written.
- Other Unicode consumers may treat the file as a complete Unicode source artifact even if they do not consume this particular property.

The chunk depends on the earlier file header and section marker for version and semantic context, and on later `NFKC_SCF` rows for full coverage.

## Risks And Edge Cases

- Empty mappings are significant. Treating `061C ; NFKC_SCF;` or default-ignorable ranges as identity would change folding semantics.
- Range records share one mapping sequence across every code point in the range. A consumer must expand or store ranges correctly, especially for Arabic presentation-form ranges with contextual forms.
- Multi-code-point mappings are common. Any consumer that stores only a single target scalar would truncate ligatures, compatibility symbols, and Arabic forms.
- The file format uses comments for category and names; parsers should not depend on comment text for semantic mapping, but comments are useful for validation and diagnostics.
- GCC's visible `makeucnid.cc` and Rust generator currently ignore `NFKC_SCF`, so changes in this chunk may not affect generated GCC tables unless another consumer is added or parser behavior changes. A whole-file report should not overstate direct runtime impact from this chunk alone.
- The chunk begins and ends inside a larger sorted property section. Boundary-only review cannot validate the section total, final ordering, non-overlap, or the transition into following Unicode blocks.

## Unresolved Cross-Chunk References

- Lines before 9590 contain the `NFKC_SCF` section header, `@missing` rule, ASCII/Latin/Greek records, and the start of Cyrillic mappings.
- Lines after 12680 continue the Arabic presentation-form mappings from `FDB9` onward, then proceed into later presentation forms, CJK compatibility records, tag characters, variation selectors, and the section total.
- Whole-file integration must reconcile this chunk with the earlier `NFKC_CF` full case-fold section and with earlier normalization quick-check sections, because different consumers read different property families from the same file.
- Consumer behavior outside the visible `makeucnid.cc` and Rust generator should be checked before claiming that `NFKC_SCF` has no generated-output impact in the repository.
