# Chunk Research: chunk_f06c9441e88b_0009

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 38730-40575

## Scope

This chunk is the tail of GCC's vendored `UnicodeData.txt` input file. It contains 1,846 semicolon-delimited Unicode character records from code point `1F7B9` through the final assigned Unicode scalar sentinel `10FFFD`. The visible data covers supplemental symbols and pictographs, supplemental arrows, segmented digits, CJK ideograph extension range sentinels, CJK compatibility ideographs, tag characters, supplementary variation selectors, and the plane 15/16 private-use range sentinels.

This is data, not executable code. Its "APIs" are the UnicodeData field contract and the assumptions made by GCC's Unicode table generators when they parse this file.

## Data API

Each record follows the 15-field UnicodeData format:

`code;name;general_category;canonical_combining_class;bidi_class;decomposition;decimal;digit;numeric;bidi_mirrored;unicode_1_name;iso_comment;uppercase;lowercase;titlecase`

Visible category and bidi-class distribution:

- General categories: `So` 926 records, `Lo` 560 records, `Mn` 240 records, `Cf` 97 records, `Nd` 10 records, `Sm` 9 records, and `Co` 4 range-sentinel records.
- Bidi classes: `ON` 935 records, `L` 564 records, `NSM` 240 records, `BN` 97 records, and `EN` 10 records.
- Canonical combining class is `0` for all records in this chunk, including the variation selectors.
- Case mapping fields are empty throughout this chunk.
- Most records have no numeric value. The segmented digits `1FBF0..1FBF9` are `Nd`, bidi `EN`, have decimal/digit/numeric values `0..9`, and compatibility decompositions `<font> 0030` through `<font> 0039`.
- The CJK compatibility ideographs `2F800..2FA1D` are `Lo`, bidi `L`, and mostly carry canonical decomposition mappings to unified CJK code points. One visible record, `2F890`, also has numeric value `9`.

Important range-sentinel APIs in this chunk:

- `20000..<2A6DF>` CJK Ideograph Extension B.
- `2A700..<2B73F>` CJK Ideograph Extension C.
- `2B740..<2B81D>` CJK Ideograph Extension D.
- `2B820..<2CEAD>` CJK Ideograph Extension E.
- `2CEB0..<2EBE0>` CJK Ideograph Extension F.
- `2EBF0..<2EE5D>` CJK Ideograph Extension I.
- `30000..<3134A>` CJK Ideograph Extension G.
- `31350..<323AF>` CJK Ideograph Extension H.
- `323B0..<33479>` CJK Ideograph Extension J.
- `F0000..<FFFFD>` Plane 15 Private Use.
- `100000..<10FFFD>` Plane 16 Private Use.

## Control Flow

There is no in-file control flow. Downstream control flow is parser-driven:

- `contrib/unicode/from_glibc/unicode_utils.py` reads every `UnicodeData.txt` line, validates the 15-field layout, ignores surrogate ranges, expands `*, First>`/`*, Last>` pairs into per-code-point attributes, and stores fields such as category, bidi class, decomposition, numeric value, and case mappings.
- `contrib/unicode/from_glibc/utf8_gen.py` also detects non-surrogate `First`/`Last` pairs. For this chunk, CJK extension and private-use pairs are converted into generated UTF-8 charmap ranges rather than individual literal rows.
- `libcpp/makeucnid.cc` reads the combining class and canonical decomposition fields from `UnicodeData.txt`. It skips compatibility decompositions beginning with `<`, so the segmented digit `<font>` mappings are ignored for identifier normalization, while CJK compatibility ideograph canonical mappings remain relevant.
- `libcpp/makeuname2c.cc` reads names from `UnicodeData.txt` and has special handling for generated-name ranges. The CJK extension `First`/`Last` records in this chunk are part of that generated-name validation path.

## State And Generated Outputs

The chunk contributes persistent generated state indirectly:

- `libcpp/ucnid.h` receives normalization and identifier-related data derived partly from canonical decomposition and combining-class fields.
- `libcpp/uname2c.h` receives name-to-codepoint lookup data and generated-name range support for CJK ideographs.
- `libcpp/generated_cpp_wcwidth.h` is generated through the GCC/glibc Unicode pipeline and depends on category/range data for printable and width behavior.
- libstdc++ Unicode tables are not generated directly from this `UnicodeData.txt` file in the visible script, but this file must remain version-consistent with adjacent Unicode data files such as `DerivedGeneralCategory.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `DerivedCoreProperties.txt`, and `emoji-data.txt`.

The visible data also carries state-like classification effects:

- `Cf` tag characters `E0001` and `E0020..E007F` are format controls with bidi `BN`.
- `Mn` variation selectors `E0100..E01EF` are nonspacing marks with bidi `NSM`; these affect combining/width logic in consumers that use general category directly.
- `Co` private-use records are only range sentinels here, but downstream range expansion treats their interior code points as assigned private-use scalars.

## Dependencies

The chunk depends on UnicodeData format stability and on consumers preserving field positions exactly. Empty fields are significant and cannot be collapsed.

Local repo consumers and related files include:

- `sources/gcc/contrib/unicode/README`, which documents the Unicode update workflow and generated outputs.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which parses `UnicodeData.txt` into `UNICODE_ATTRIBUTES`.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py`, which expands `First`/`Last` ranges for UTF-8 charmap and width generation.
- `sources/gcc/contrib/unicode/gen_wcwidth.py`, which wraps the glibc-derived logic for `generated_cpp_wcwidth.h`.
- `sources/gcc/libcpp/makeucnid.cc`, which consumes combining classes and canonical decompositions.
- `sources/gcc/libcpp/makeuname2c.cc`, which consumes names, aliases, and generated CJK-name ranges.
- Adjacent Unicode data files in the same directory, especially `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `NameAliases.txt`, `HangulSyllableType.txt`, and `DerivedGeneralCategory.txt`.

## Risks And Edge Cases

- Range sentinel correctness is critical. The `First` and `Last` records must have matching attributes after the name suffix is normalized; `unicode_utils.py` treats mismatches as a broken range. A missing or reordered endpoint would corrupt expansion for large CJK/private-use ranges.
- The chunk includes the highest Unicode scalar range endpoint, `10FFFD`. Consumers must keep codepoint storage and array bounds valid through `0x10FFFF`; `makeucnid.cc` and `makeuname2c.cc` explicitly reject code points above their `MAX_CODE_POINT`.
- The CJK compatibility ideograph region has hundreds of canonical decompositions. Consumers that skip all decomposition fields would lose compatibility normalization data; consumers that mistakenly skip only tagged decompositions must preserve the untagged CJK mappings.
- The segmented digits are non-ASCII `Nd` records with decimal values. The glibc-derived `is_digit` logic deliberately limits C/POSIX digit behavior to ASCII `0030..0039`, while other consumers may treat `Nd` more broadly. Regeneration changes here can therefore affect different tables differently.
- Variation selectors are `Mn` and `NSM` with combining class `0`. Width and combining logic that assumes all `Mn` are zero-width may classify this block through category rather than combining class.
- Tag characters are `Cf` and bidi `BN`; any table that escapes, hides, or treats format controls specially depends on this classification being synchronized with `DerivedGeneralCategory.txt` and `DerivedCoreProperties.txt`.
- `makeuname2c.cc` has a manually maintained `generated_ranges` table described by the README as requiring Unicode-standard updates. The CJK Extension G/H/J endpoints in this chunk must match that table's expectations or generation can fail.
- This file is vendored Unicode data. Manual edits to individual records risk making it inconsistent with other Unicode data files from the same standard version.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier supplemental symbols and pictographs before `1F7B9`; any complete account of the `1F300..1FAFF` width and pictograph ranges needs that context.
- Earlier chunks contain most BMP records, ASCII digits, core identifier characters, normalization examples, Hangul syllable ranges, and surrogate sentinels referenced by parser comments.
- The complete UnicodeData range-pair pattern begins before this chunk with earlier CJK and Hangul `First`/`Last` pairs; this chunk only shows CJK Extensions B-J and private-use plane pairs.
- The exact generated-name policy for CJK ranges is in `libcpp/makeuname2c.cc` and the Unicode standard tables referenced by the README, not in this data chunk.
- Final behavior depends on merge-time comparison with adjacent Unicode files, especially derived properties and East Asian width data, which are outside this oversized source file.
