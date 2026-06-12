# Research: sources/gcc/contrib/unicode/DerivedNormalizationProps.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4228847e0c0a_0001: lines 1-3380
- chunk_0c8be009b43f_0002: lines 3381-6500
- chunk_d802727240da_0003: lines 6501-9589
- chunk_1f1e95d3c930_0004: lines 9590-12680
- chunk_c64b332d8614_0005: lines 12681-15693
- chunk_0259de7bff7c_0006: lines 15694-16368

## Synthesized Findings

### chunk_4228847e0c0a_0001 lines 1-3380

# Chunk Research: chunk_4228847e0c0a_0001

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 1-3380

## Overview

This chunk is the opening portion of the generated Unicode Character Database file `DerivedNormalizationProps-17.0.0.txt`, dated 2025-01-27. It is data, not executable code. The file supplies derived normalization properties consumed by GCC Unicode table generators, especially `libcpp/makeucnid.cc` and `gcc/rust/util/make-rust-unicode.py`.

Within this range the file contains complete sections for:

- `FC_NFKC_Closure` / `FC_NFKC`, deprecated since Unicode 6.0.0, with 664 mapping records.
- `Full_Composition_Exclusion`, with 74 explicit records in this chunk and 1120 total code points after ranges expand.
- `NFD_Quick_Check=No`, with 253 range records and 13253 total code points.
- `NFC_Quick_Check=No` and `NFC_Quick_Check=Maybe`, with 74 `N` records and 50 `M` records, covering 1120 and 132 code points respectively.
- `NFKD_Quick_Check=No`, with 560 records and 17086 total code points.
- `NFKC_Quick_Check=No` and `NFKC_Quick_Check=Maybe`, with 395 `N` records and 50 `M` records in this chunk, covering 4965 and 132 code points respectively.
- Deprecated expansion marker sections for `Expands_On_NFD`, `Expands_On_NFC`, `Expands_On_NFKD`, and `Expands_On_NFKC`.

The chunk also begins the `NFKC_Casefold (NFKC_CF)` mapping section at line 2984. That table is incomplete here: this chunk ends at line 3380 on `042A ; NFKC_CF; 044A`, in the middle of Cyrillic uppercase-to-lowercase casefold mappings.

## APIs And Data Contracts

The file format is the UCD semicolon-delimited property format:

- Binary/range properties use `codepoint-or-range ; property`.
- Quick-check properties use `codepoint-or-range ; *_QC ; N` or `M`.
- Mapping properties use `codepoint-or-range ; property ; mapping-codepoints`.
- Comments after `#` carry general category, range counts, and character names but are not part of the machine-readable key.
- `@missing` comments establish defaults: omitted `NFD_QC`, `NFC_QC`, `NFKD_QC`, and `NFKC_QC` values are `Yes`; omitted `NFKC_CF` values map to the code point itself.

Important parser-facing property names visible in this chunk are `FC_NFKC`, `Full_Composition_Exclusion`, `NFD_QC`, `NFC_QC`, `NFKD_QC`, `NFKC_QC`, `Expands_On_*`, and `NFKC_CF`.

Downstream GCC consumers use only part of the visible surface:

- `gcc/rust/util/make-rust-unicode.py` reads `Full_Composition_Exclusion` and `NFC_QC` records. It appends composition-exclusion ranges and splits `NFC_QC` records into `NFC_QC_NO_RANGES` and `NFC_QC_MAYBE_RANGES`.
- `libcpp/makeucnid.cc` scans lines for literal substrings `; NFC_QC; N`, `; NFKC_QC; N`, and `; NFC_QC; M`, then marks `not_NFC`, `not_NFKC`, and `maybe_not_NFC` flags for every code point in each range.
- `sources/gcc/contrib/unicode/README` documents this file as one of the checked-in Unicode inputs used to regenerate `libcpp/ucnid.h` and related Unicode support tables.

No in-tree consumer found in this subset appears to parse `FC_NFKC`, `Expands_On_*`, or `NFKC_CF` from this file directly, although those sections remain part of the upstream UCD contract.

## Control Flow

There is no runtime control flow in this chunk. The effective data flow for regeneration is:

1. A generator opens `DerivedNormalizationProps.txt`.
2. It scans line by line, ignoring comments and blank lines.
3. For selected property names or literal quick-check patterns, it parses the first field as either one code point or an inclusive range.
4. It applies the parsed range to generator state:
   - Rust generator: collects range arrays for NFC quick-check and composition exclusions.
   - libcpp generator: sets per-code-point normalization flags over full Unicode scalar arrays.
5. Later generator stages combine these flags with `UnicodeData.txt`, `DerivedCoreProperties.txt`, and GCC-specific identifier tables to emit C/C++ lookup tables.

Section order is meaningful mainly for humans and for simple scanners. The downstream code does not require a full semantic parse of all preceding sections, but it assumes the exact property spellings and semicolon spacing patterns continue to match the current UCD file.

## State

This chunk establishes several independent state tables for consumers:

- `Full_Composition_Exclusion` marks code points excluded from canonical recomposition. The Rust generator uses this to avoid emitting recomposition pairs for excluded characters.
- `NFC_QC=No` marks characters that are definitely not NFC-normalized as individual code points. Both Rust and libcpp consume this.
- `NFC_QC=Maybe` marks context-dependent cases, usually combining marks, requiring surrounding-character analysis. Both Rust and libcpp consume this; libcpp later uses these flags when generating contextual NFC checks for identifiers.
- `NFKC_QC=No` marks characters that are definitely not NFKC-normalized. `libcpp/makeucnid.cc` consumes `N` records only; it ignores `NFKC_QC=Maybe` in this source.
- `NFD_QC`, `NFKD_QC`, `Expands_On_*`, `FC_NFKC`, and `NFKC_CF` encode additional normalization-derived facts. They are visible state in the data file but are not used by the GCC consumers identified above.

The `NFKC_CF` section has an extra state convention: an empty mapping means the character maps to nothing. This appears in this chunk for default-ignorable code points such as `00AD` and `034F`.

## Dependencies

This chunk depends on Unicode 17.0.0 UCD semantics and formatting. The header points to Unicode Standard Annex #44 documentation and Unicode terms of use.

Operational dependencies are external to this data file:

- `UnicodeData.txt` supplies canonical decomposition and combining-class data needed to interpret composition exclusions and quick-check properties.
- `DerivedCoreProperties.txt` supplies identifier-related properties used by libcpp and Rust Unicode generation.
- `CaseFolding.txt` and default-ignorable definitions are referenced by the derivation comments for `FC_NFKC` and `NFKC_CF`, although they are not parsed from this chunk by the observed GCC code.

## Risks

- The file is generated upstream data; manual edits would risk breaking Unicode conformance and reproducibility.
- `libcpp/makeucnid.cc` uses substring matching with exact spacing, for example `; NFC_QC; N`. If a future UCD release changes spacing while preserving semantics, that parser could silently miss records.
- `make-rust-unicode.py` parses semicolon fields more structurally, but it asserts that `NFC_QC` values are only `N` or `M`; unexpected values or altered property names would abort generation.
- Binary property records in this chunk have no third data field. Generic parsers must tolerate absent/empty mapping fields for `Full_Composition_Exclusion` and `Expands_On_*`.
- Mapping records may contain multiple code points or an intentionally empty mapping. `NFKC_CF` includes both cases, so consumers that eventually parse this section need list-valued mappings and deletion mappings.
- This chunk cuts through `NFKC_CF`; any per-file or per-section analysis must merge with the following chunk before claiming complete NFKC casefold coverage.
- `NFKC_QC=Maybe` records are present but ignored by the identified libcpp parser. That may be intentional for identifier validation, but it is a visible semantic gap to confirm against Unicode normalization requirements.

## Unresolved Cross-Chunk References

- `NFKC_CF` begins in this chunk and continues through later chunks. Complete totals, range coverage, and stability guarantees cannot be assessed from this chunk alone.
- Later sections for `NFKC_Simple_Casefold (NFKC_SCF)` and `Changes_When_NFKC_Casefolded (CWKCF)` are outside this range.
- The `Total code points: 10583` count for `NFKC_CF` appears after line 9180, outside this chunk.
- Any merged report should reconcile whether GCC intentionally ignores `FC_NFKC`, `Expands_On_*`, `NFKC_CF`, `NFKC_SCF`, `CWKCF`, and `NFKC_QC=Maybe`, or whether those are only carried because this file mirrors upstream UCD wholesale.


### chunk_0c8be009b43f_0002 lines 3381-6500

# Chunk Research: chunk_0c8be009b43f_0002

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`  
Line range: 3381-6500

## Scope And Role

This chunk is a middle slice of the Unicode Character Database file `DerivedNormalizationProps-17.0.0.txt`, inside the `NFKC_Casefold (NFKC_CF)` derived property table. It is data only: there are no functions, classes, macros, or executable statements. Consumers parse each record as a code point or code point range, the property name `NFKC_CF`, a replacement mapping that may be empty, and a comment carrying general category/count/name metadata.

The visible table entries define NFKC casefold mappings for loose matching and identifier handling. The section header before this chunk states that `NFKC_CF` is built by repeatedly applying NFKC, case folding, and removal of default-ignorable code points to a stable result; omitted code points map to themselves. This chunk starts mid-table at Cyrillic capital letter mappings and ends mid-Arabic Presentation Forms-A ligature mappings.

## Data Shape And APIs

There is no callable API in this chunk. The stable data contract visible from the file is:

- Field 1: a source code point such as `042B`, or a range such as `115F..1160`.
- Field 2: the derived property label, always `NFKC_CF` in this chunk.
- Field 3: zero or more mapped code points. Empty mappings are intentional and remove default-ignorable characters from the folded output.
- Comment: Unicode general category, optional range count in brackets, and character/range names.

Within lines 3381-6500 there are 3,120 data records, including 85 range records. Of those records, 1,090 map to multiple code points and 12 have an empty mapping. The chunk is therefore not just simple lowercase conversion: it also includes compatibility decompositions, presentation-form decompositions, symbol expansions, spacing/format removals, and script-specific canonicalized forms.

Major visible mapping groups include:

- Cyrillic and Armenian casefold mappings from capital letters to small letters, plus Armenian small ligature `0587` to `0565 0582`.
- Arabic, Indic, Thai, Lao, Tibetan, Georgian, Cherokee, Khmer, Mongolian, and Hangul normalization/folding records.
- Latin, Greek, Cyrillic, Georgian, and Cherokee extended casefold records, including modifier letters and compatibility letters.
- Default-ignorable or format-control removals such as `061C`, `115F..1160`, `17B4..17B5`, `180B..180F`, `200B..200F`, `202A..202E`, `2060..206F`, and `3164`.
- Whitespace, punctuation, symbol, fraction, numeral, enclosure, CJK radical, Kangxi radical, kana, Hangul compatibility, CJK compatibility ideograph, Latin ligature, Armenian presentation, and Arabic presentation-form compatibility mappings.
- Arabic Presentation Forms-A mappings from `FB00` through the chunk end at `FDA7`, with many records decomposing shaped Arabic letters and ligatures to base Arabic sequences.

## Control Flow

There is no runtime control flow. Effective behavior is determined by parser logic outside this file:

1. Read records in source order.
2. Ignore comments except for metadata validation or diagnostics.
3. Apply the `NFKC_CF` mapping to listed code points/ranges.
4. For missing code points, use the section-level default mapping to the same code point.
5. For strings, apply NFC after per-character mapping, because adjacent characters can interact after decomposition and folding.

Chunk-local ordering is significant for table-generation consumers because ranges and singletons are presented in ascending code point order. This chunk begins immediately after the previous Cyrillic entry `042A` and ends immediately before the next Arabic ligature entry `FDA8`, so the surrounding chunks are needed for a complete contiguous table.

## State And Invariants

The only state represented here is immutable Unicode data. Important invariants visible in this chunk:

- Every data line uses the `NFKC_CF` property.
- Mappings may be empty, one code point, or multiple code points.
- Ranges may map every source code point in the range to the same target sequence, as with many Arabic presentation-form ranges and default-ignorable ranges.
- Empty mappings encode removal, not parse failure.
- Comments include useful but non-authoritative metadata; parsers should treat the semicolon-separated fields as the data source.
- Omitted code points outside the explicit records are unchanged by the property-level `@missing` rule.

General-category metadata in this slice spans letters (`L&`, `Lo`, `Lm`), marks (`Mn`), numbers (`No`, `Nl`), separators (`Zs`), controls/formats (`Cf`, one `Cn` reserved entry), punctuation, symbols, and currency. A consumer that assumes only letters or only one-to-one case mappings would lose required normalization behavior.

## Dependencies

This chunk depends on Unicode Standard Annex #44 / UCD parsing conventions described in the file header. It also depends on the `NFKC_CF` section header before line 3381 for the property semantics, missing-value rule, and warning about applying NFC to strings after mapping.

Likely repository consumers are Unicode table generators or compiler front-end identifier logic that ingest GCC's vendored Unicode data. Such consumers must handle:

- Hexadecimal code point parsing.
- Inclusive ranges with `..`.
- Empty mapping fields.
- Variable-length mapping sequences.
- Comments that sometimes omit extra spacing, such as later Arabic ligature records in adjacent lines using `#Lo`.
- Unicode version coupling: this file is for Unicode 17.0.0 and should stay consistent with the other UCD files in `sources/gcc/contrib/unicode`.

## Risks And Edge Cases

- The chunk starts and ends mid-section. A standalone parser test using only this chunk would miss the `NFKC_CF` header and the `@missing` rule.
- Empty mappings are easy to mishandle as malformed rows. In this slice they deliberately remove default-ignorable code points and format controls.
- Multi-code-point mappings require output buffers or generated tables that can represent sequences, not just scalar replacement values.
- Several mappings expand to sequences containing spaces, combining marks, Arabic marks, or multiple ideographs. String-level NFC recomposition after mapping is required by the section note.
- Range records with a shared mapping must not be misread as one source code point. Examples include Hangul fillers, Unicode spaces, bidi format controls, Arabic presentation-form ranges, and CJK compatibility ideograph ranges.
- The `2065` reserved entry has category `Cn` and an empty mapping. Consumers should not reject it solely because it is reserved in the comment metadata.
- Arabic presentation-form decompositions dominate the end of the chunk. Incorrect handling can affect identifier/security-sensitive loose matching in Arabic-script text.
- Manual edits are high risk because this file is generated Unicode data; consistency depends on the Unicode version and companion data files.

## Unresolved Cross-Chunk References

- Lines before 3381 contain the start of the `NFKC_CF` section, the `@missing` rule, and the beginning of Latin/Greek/Cyrillic mappings. They are required to reconstruct complete section semantics and the first part of the ordered table.
- Line 3381 starts at `042B`; the immediately preceding Cyrillic capital mapping `042A ; NFKC_CF; 044A` is outside this chunk.
- Line 6500 ends at `FDA7`; Arabic ligature mappings continue at `FDA8` and later through additional Arabic Presentation Forms, variation selectors, vertical/small forms, and other compatibility records outside this chunk.
- Whole-file behavior also depends on earlier derived normalization properties and later `NFKC_CF` records, plus any GCC generator/parser code that consumes this text file.


### chunk_d802727240da_0003 lines 6501-9589

# Chunk Research: chunk_d802727240da_0003

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 6501-9589

## Scope

This chunk is a data-only slice of Unicode Character Database file `DerivedNormalizationProps-17.0.0.txt`. It contains no executable functions, classes, macros, or in-repository control logic. The chunk starts in the middle of the `NFKC_Casefold (NFKC_CF)` derived property table and ends in the early Cyrillic portion of the following `NFKC_Simple_Casefold (NFKC_SCF)` table.

Within this range there are 3,071 non-comment data records:

- `NFKC_CF`: 2,679 records, from line 6501 through line 9179.
- `NFKC_SCF`: 392 records, from line 9198 through line 9589.

The `NFKC_CF` section is completed in this chunk, including its `# Total code points: 10583` summary at line 9181. The `NFKC_SCF` section header and explanatory comments begin at line 9185, but that property continues beyond line 9589.

## APIs and Data Format

The practical API exposed by this file is its stable UCD text format. Each data row has the form:

`<code point or range> ; <property> ; <mapping sequence> # <General_Category> [optional count] <character name/range>`

Important parser-visible fields in this chunk:

- Field 1 is a hexadecimal scalar value or inclusive range, such as `FDA8`, `FE00..FE0F`, or `E01F0..E0FFF`.
- Field 2 is either `NFKC_CF` or `NFKC_SCF`.
- Field 3 is a space-separated mapping sequence of hexadecimal code points, or an empty mapping for removals/default-ignorable handling.
- The trailing comment carries Unicode general category and names. Several comments use compact formatting such as `#Lo` or `#So`, so consumers should parse the semicolon fields rather than depend on fixed comment spacing.

The visible property definitions are:

- `NFKC_CF`, defined before this chunk, maps characters for NFKC case folding. This chunk includes Arabic presentation forms, fullwidth/halfwidth forms, mathematical alphanumeric symbols, CJK compatibility ideographs, language/tag characters, variation selectors, and reserved default-ignorable ranges.
- `NFKC_SCF`, introduced at lines 9185-9196, is described as removing case, compatibility, and default-ignorable variations for loose matching and identifiers. Its construction is applying NFKC, simple case folding, and removal of `Default_Ignorable_Code_Points` repeatedly until stable.

The `@missing` rule for `NFKC_SCF` is visible at line 9193: omitted code points map to themselves. The corresponding `NFKC_CF` `@missing` rule is outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the data order consumed by Unicode-data importers:

- Lines 6501-9179 continue and finish `NFKC_CF`.
- Line 9181 gives the completed `NFKC_CF` code point count.
- Lines 9183-9196 separate and document the next derived property.
- Lines 9198-9589 start `NFKC_SCF` records.

Any executable behavior comes from downstream tooling that parses the file and builds lookup tables or normalization/case-folding logic. The warning at lines 9190-9191 is semantic control guidance for consumers: when applying `NFKC_SCF` to strings, each character mapping must be followed by NFC because adjacent mapped characters can interact.

## State and Invariants

All state in this chunk is immutable generated Unicode data. Important invariants:

- Record order is by source code point/range within each property section and should remain monotonic for efficient table generation.
- Ranges are inclusive and represent every scalar in the range sharing the same mapping.
- Omitted code points are not absent errors; they are governed by the property's `@missing` rule and map to themselves.
- Empty mapping fields are significant. In this chunk they occur for `NFKC_CF` default-ignorable or reserved ranges such as variation selectors, zero width no-break space, tag characters, and high-plane reserved ranges, and for `NFKC_SCF` entries such as `00AD` and `034F`.
- Mapping lengths vary. In this chunk, `NFKC_CF` mappings range from empty to 18 code points, with the longest visible mapping at line 6543 for `FDFA`. `NFKC_SCF` mappings range from empty to three code points, with three-code-point fraction mappings beginning at line 9236.
- The `NFKC_CF` section's total of 10,583 code points depends on all chunks for that property, not just the 2,679 code points represented by this range.

## Dependencies

This file depends on Unicode 17.0.0 UCD semantics, noted in the file header outside this chunk. Visible dependencies include:

- Unicode normalization forms `NFKC` and `NFC`.
- Unicode case folding, specifically simple case folding for `NFKC_SCF`.
- `Default_Ignorable_Code_Points`, which explains empty mappings for variation selectors, tags, format controls, and some reserved ranges.
- Unicode scalar values, general categories, and character names from the broader UCD.
- Downstream GCC/contrib Unicode import code or generated tables that parse `DerivedNormalizationProps.txt`.

No C/C++ symbols, build-system targets, or in-source functions are declared by this chunk directly.

## Risks

- Empty mapping fields are easy to mishandle. Treating an empty field as "same as source" would preserve characters that these properties intend to remove.
- The chunk starts mid-`NFKC_CF`; a parser or reviewer limited to this range cannot see that section's header, derivation notes, or `@missing` rule.
- The chunk ends mid-`NFKC_SCF`; it cannot validate that property's final total count or later script ranges.
- Comment spacing is inconsistent enough that fixed-column parsing would be fragile. Semicolon-delimited fields are the reliable structure.
- Some mappings expand to multiple code points, including spaces and combining marks. Consumers that assume one-to-one mappings will produce incorrect loose matching or identifier comparison behavior.
- The `NFKC_SCF` note requiring NFC after per-character mapping is a cross-character normalization requirement. Applying records independently without recomposition can leave strings in the wrong normalized form.
- High-plane reserved ranges with empty mappings, especially `E01F0..E0FFF`, may surprise consumers that expect only assigned characters in derived property data.

## Unresolved Cross-Chunk References

- The `NFKC_CF` section header, derivation comments, and `@missing` rule are before line 6501.
- The `NFKC_CF` records before `FDA8` are outside this chunk but are needed to verify the line 9181 total of 10,583 code points.
- The rest of `NFKC_SCF` after `0468` is outside this chunk, including later Cyrillic, other scripts, symbols, default-ignorable removals, and the final total.
- The precise downstream parser/generator that consumes this file is outside the chunk; this report infers parser obligations from the UCD text format visible here.


### chunk_1f1e95d3c930_0004 lines 9590-12680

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


### chunk_c64b332d8614_0005 lines 12681-15693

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


### chunk_0259de7bff7c_0006 lines 15694-16368

# Chunk Research: chunk_0259de7bff7c_0006

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 15694-16368

## Scope

This chunk is the tail of the Unicode Character Database `DerivedNormalizationProps.txt` table for the `Changes_When_NFKC_Casefolded` derived property. Every data record in the range assigns one code point or code point range to `Changes_When_NFKC_Casefolded`; the chunk then ends the property with `# Total code points: 10583` and closes the file with `# EOF`.

The visible records begin at `1E04` (`LATIN CAPITAL LETTER B WITH DOT BELOW`) and end at `E01F0..E0FFF` (`<reserved-E01F0>..<reserved-E0FFF>`). Within this chunk there are 671 semicolon-delimited data records covering 9,785 code points. The full-property total printed at line 16366 is 10,583 code points, so the remaining 798 code points belong to earlier lines of the same property outside this chunk.

## APIs And Data Contract

There are no executable APIs in this chunk. The exposed contract is the UCD text data format consumed by Unicode table generators:

- Field 1 is a scalar value or inclusive hexadecimal scalar range, for example `1E9A..1E9B`, `FF10..FF19`, or `2F800..2FA1D`.
- Field 2 is always `Changes_When_NFKC_Casefolded`.
- The trailing comment records the general category abbreviation and, for ranges, a bracketed code point count plus descriptive character-name bounds.
- Blank lines and `#` comments are metadata, not property records.

The property entries mark characters that change under NFKC case folding. In this chunk those include Latin, Greek, modifier, compatibility punctuation, superscript/subscript, letterlike symbols, CJK compatibility, Arabic presentation/mathematical forms, fullwidth and halfwidth forms, mathematical alphanumeric symbols, tag characters, variation selectors, and reserved ranges.

## Control Flow

The file itself has no runtime control flow. Downstream consumers should parse the range from the first field, confirm or use the property token from the second field, and add every scalar in the inclusive range to the `Changes_When_NFKC_Casefolded` set.

The chunk is ordered by increasing code point. Consumers that generate compressed lookup tables can preserve range order and merge only where adjacent ranges have the same property and compatible metadata needs. Comment categories are informative and should not drive membership, because the authoritative field is the property token before `#`.

The final control marker is `# EOF`; there is no following data section after this chunk. The `# Total code points: 10583` line validates the entire `Changes_When_NFKC_Casefolded` property section, not this chunk alone.

## State

The persistent state represented here is membership in one derived Unicode property set. Important visible state groupings include:

- `L&`: 1,941 code points in this chunk, dominated by uppercase or styled letters that fold or normalize to other forms.
- `Lo`: 2,124 code points, including Arabic presentation/mathematical ranges and the 542-code-point CJK compatibility ideograph range `2F800..2FA1D`.
- `Cn`: 3,769 reserved code points, mostly the terminal reserved ranges under `E0000..E0FFF`.
- `So`: 936 symbol code points, including enclosed, squared, musical, and outlined compatibility symbols.
- Other visible categories include `Cf`, `Lm`, `Mn`, `Nd`, `No`, `Po`, `Sm`, `Sc`, separators, brackets, dashes, and connector punctuation.

The chunk also contains default-ignorable or format-oriented ranges such as `200B..200F`, `202A..202E`, `2060..206F`, `FEFF`, tag characters, and variation selectors. These are relevant because NFKC casefolding includes removal of default-ignorable code points in the wider property definition.

## Dependencies

This chunk depends on the surrounding `DerivedNormalizationProps.txt` schema and the earlier property header for semantic meaning. The actual mapping behavior is defined by the earlier `NFKC_Casefold` data and by Unicode normalization/case-folding rules, not by this tail table alone.

Consumers depend on a Unicode data parser that understands:

- Hexadecimal code point ranges with `..`.
- Semicolon-separated property fields.
- Comments beginning with `#`.
- General category abbreviations in comments when used for diagnostics or generated comments.
- Supplementary-plane scalar values up to `E0FFF` in this chunk.

The source file version and generation metadata are outside this line range, so any consumer needing exact Unicode version provenance must read the file header elsewhere.

## Risks And Edge Cases

Reserved `Cn` ranges are explicitly present in this property tail. A parser that filters out unassigned code points before applying derived properties would silently lose intended membership for ranges such as `E0000`, `E0002..E001F`, `E0080..E00FF`, and `E01F0..E0FFF`.

Several records represent compatibility forms that normalize to ASCII or base-script forms, including fullwidth ASCII punctuation/digits/letters, superscripts/subscripts, enclosed alphanumerics, mathematical alphabets, and Arabic presentation forms. Identifier or loose-matching code that treats this table as simple lowercasing would miss compatibility decomposition and default-ignorable removal behavior.

The table has many large ranges. Expanding every scalar eagerly is simple but may be wasteful; generated compilers or libraries usually prefer range tables or interval search. Conversely, range parsing bugs are high impact here because large entries such as `1D552..1D6A5`, `2F800..2FA1D`, and `E01F0..E0FFF` account for thousands of scalars.

The comments include category labels and counts but should be treated as non-authoritative. A generator that parses category/count text instead of the code point field and property field is vulnerable to comment formatting changes.

## Unresolved Cross-Chunk References

The chunk starts in the middle of the `Changes_When_NFKC_Casefolded` section. Earlier chunks contain the property heading, the definition of the abbreviation `CWKCF`, the section introduction, and records from `0041` through `1E02`.

The actual replacement strings for changed code points are not visible here. They must be resolved from the earlier `NFKC_Casefold` mapping section or from the Unicode normalization/case-folding algorithms.

The file ends in this chunk, so there is no unresolved following section. The only trailing metadata is the full-property total and `# EOF`.

