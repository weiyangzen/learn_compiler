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
