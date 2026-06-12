# Chunk Research: chunk_c65ec0149565_0004

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 14216-18602

## Scope And Role

This chunk is a middle slice of GCC's vendored Unicode `UnicodeData.txt` file. It is data, not executable source: each visible line is a 15-field semicolon-delimited Unicode Character Database record. The chunk starts at `A771;LATIN SMALL LETTER DUM` and ends at `1084E;IMPERIAL ARAMAIC LETTER SAMEKH`, so it crosses many Unicode blocks and does not align with a semantic file or script boundary.

The range contains 4,387 records. Most records are assigned characters, but the slice also contains Unicode range sentinel pairs for Hangul syllables, surrogate ranges, and private-use ranges. GCC uses this file as an input to reproducible Unicode table generation, including libcpp identifier data, Unicode-name lookup data, and wcwidth-related output.

## APIs And Data Shape

There are no functions, classes, exported symbols, or runtime APIs in this chunk. The effective API is the UnicodeData record contract consumed by scripts and generators:

- Field 1: code point in uppercase hexadecimal, such as `A771` or `1084E`.
- Field 2: character name or range sentinel name.
- Field 3: general category.
- Field 4: canonical combining class.
- Field 5: bidirectional class.
- Field 6: decomposition mapping, including tagged compatibility mappings such as `<super>`, `<wide>`, and `<narrow>`.
- Fields 7-9: decimal digit, digit, and numeric values.
- Field 10: mirrored flag.
- Fields 11-12: old Unicode 1.0 name and ISO comment fields.
- Fields 13-15: uppercase, lowercase, and titlecase simple case mappings.

The visible data includes these major groups:

- Late Latin Extended-D and modifier letters around `A771..A7FF`, including many simple uppercase/lowercase mappings.
- Syloti Nagri, Phags-pa, Saurashtra, Devanagari extended signs, Kayah Li, Rejang, Javanese, Myanmar Extended-B, Cham, Tai Viet, Meetei Mayek, Ethiopic, and Cherokee supplement records in the `A8xx..ABxx` region.
- Hangul syllable range sentinels `AC00;<Hangul Syllable, First>` and `D7A3;<Hangul Syllable, Last>`.
- Surrogate range sentinel records `D800..DFFF` with category `Cs`.
- Private-use range sentinels `E000;<Private Use, First>` and `F8FF;<Private Use, Last>` with category `Co`.
- CJK Compatibility Ideographs and compatibility presentation forms from `F900` through the `FFxx` fullwidth/halfwidth forms.
- Supplementary-plane scripts and symbols from `10000` through `1084E`, including Linear B, Aegean and Greek numeric symbols, Old Italic, Gothic, Old Permic, Ugaritic, Old Persian, Deseret, Shavian, Osmanya, Osage, Elbasan, Caucasian Albanian, Vithkuqi, Todhri, Linear A, Cypriot, and the start of Imperial Aramaic.

Summary counts in this line range: `Lo` is dominant with 3,034 records. Other visible categories include `Ll` 333, `Lu` 192, `Mn` 125, `Po` 89, `No` 88, `Nd` 80, `Lm` 78, `Nl` 60, `Mc` 49, plus smaller sets of symbols, punctuation, currency signs, controls/format characters, private-use, and surrogates. There are 1,608 records with decomposition mappings, 80 decimal digit records, 235 records with numeric values, 20 mirrored characters, 258 records with uppercase mappings, 192 with lowercase mappings, and 258 with titlecase mappings.

## Control Flow

This chunk has no runtime control flow. Processing is driven by consumers that iterate the file in code-point order and interpret each line's fields.

Important consumer-side control flow visible in the repository:

1. `contrib/unicode/from_glibc/unicode_utils.py` parses `UnicodeData.txt` with `split(';')`, requires exactly 15 fields, ignores `Cs` surrogate records for its attribute dictionary, and expands valid `First`/`Last` range pairs into per-code-point attributes.
2. `contrib/unicode/from_glibc/utf8_gen.py` uses the same record stream to produce UTF-8 charmap lines. It expands non-surrogate ranges such as Hangul and private use, but comments surrogate records instead of treating them as ordinary characters.
3. `contrib/unicode/gen_wcwidth.py` drives the glibc-derived UTF-8 generation and converts the result into GCC's generated wcwidth header.
4. The README-documented `libcpp/makeucnid` invocation consumes `UnicodeData.txt` with normalization and derived-property files to produce `libcpp/ucnid.h`.
5. The README-documented `libcpp/makeuname2c` invocation consumes `UnicodeData.txt` and `NameAliases.txt` to produce `libcpp/uname2c.h`.

Within this chunk, sequencing matters because range sentinels must appear as adjacent, ordered pairs and because consumers assume monotonically increasing code points.

## State And Invariants

The state is immutable upstream Unicode data checked into GCC source control. The main invariants are structural rather than algorithmic:

- Every record must remain 15 semicolon-delimited fields.
- Code points must stay sorted and unique, except that range expansion is represented by `First`/`Last` sentinel pairs rather than every scalar value.
- `First` and `Last` range records must match on all fields except the code point and the `, First>` / `, Last>` suffix convention.
- Surrogates are present in `UnicodeData.txt` as `Cs` range sentinels but are not Unicode scalar values; consumers deliberately special-case or ignore them.
- Numeric fields must retain the UnicodeData distinction between decimal digit, digit, and numeric values.
- Case mapping fields are simple one-code-point mappings, not full case-folding data.
- Decomposition mappings are raw UCD mappings; tagged compatibility forms such as `<super>`, `<wide>`, and `<narrow>` are semantically different from canonical decompositions.

The chunk includes combining marks with nonzero combining classes: most records have class `0`, but visible nonzero classes include `7`, `9`, `26`, `220`, and `230`. Width, identifier, normalization, and display behavior can depend on these fields even though this file itself only stores them.

## Dependencies

Direct dependencies and consumers visible from the repository include:

- `sources/gcc/contrib/unicode/README`, which defines this file as one of the Unicode Consortium inputs used to regenerate GCC Unicode tables.
- `sources/gcc/contrib/unicode/unicode-license.txt`, which governs the vendored Unicode data files.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which builds `UNICODE_ATTRIBUTES` from this file and validates field count and range-pair consistency.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py`, which consumes raw UnicodeData lines for CHARMAP and width generation.
- `sources/gcc/contrib/unicode/gen_wcwidth.py`, which orchestrates GCC wcwidth table generation from the glibc-derived output.
- `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt` and `DerivedCoreProperties.txt`, which are paired with `UnicodeData.txt` for identifier table generation.
- `sources/gcc/contrib/unicode/NameAliases.txt`, paired with `UnicodeData.txt` for Unicode-name-to-code-point lookup generation.
- `sources/gcc/contrib/unicode/EastAsianWidth.txt`, `HangulSyllableType.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and `DerivedGeneralCategory.txt`, which provide related properties used by adjacent Unicode generation scripts.
- `sources/gcc/libcpp/makeucnid.cc` and `sources/gcc/libcpp/makeuname2c.cc`, referenced by the README as compiled generators that consume this data.

External dependency is the Unicode Character Database version vendored in this directory. The nearby ChangeLog and README indicate the directory has been updated to Unicode 17.0.0-era data.

## Risks And Edge Cases

- Treating this as normal hand-editable text is risky. A single changed semicolon, missing field, unsorted code point, or altered range sentinel can break multiple generators.
- The chunk begins in the middle of a Unicode block and ends in the middle of the Imperial Aramaic block. Per-file analysis must merge neighboring chunks before making whole-block conclusions.
- The Hangul syllable range is represented by only two lines but expands to many code points in consumers. Tools that do not understand `First`/`Last` pairs will undercount or omit Hangul syllables.
- Surrogates are deliberately present but invalid as Unicode scalar values. Consumers diverge: `unicode_utils.py` ignores `Cs`, while `utf8_gen.py` comments surrogate charmap lines for glibc compatibility.
- Private-use range sentinels are ordinary range sentinels to some consumers but carry no standardized names or character semantics.
- Compatibility decomposition records in `F900..FFEE` and modifier-letter records such as `10781..107BA` can affect normalization and display-width assumptions. Collapsing tagged decompositions into canonical mappings would be wrong.
- Numeric-looking ideographs and number symbols have numeric values without necessarily being `Nd`. Consumers must not infer decimal-digit behavior from field 9 alone.
- Bidirectional classes vary across this slice, including `L`, `R`, `AL`, `NSM`, `ON`, `EN`, `ET`, `ES`, and `CS`; display or identifier code that assumes all visible scripts are left-to-right would be wrong.

## Unresolved Cross-Chunk References

- Lines before 14216 contain the beginning of Latin Extended-D and earlier UnicodeData records; several case mappings in this chunk point to code points outside the requested range, such as `0265`, `0266`, `025C`, and related phonetic letters.
- Lines after 18602 continue the Imperial Aramaic block and the rest of supplementary-plane UnicodeData records. The chunk does not establish where that block closes.
- Whole-file range validation requires checking all `First`/`Last` pairs outside this chunk as well as the pairs visible here.
- Whole-file Unicode version consistency depends on matching this file with the sibling UCD files in `contrib/unicode`, especially derived properties, East Asian width, grapheme break, emoji, and name alias data.
- Generated outputs such as `libcpp/ucnid.h`, `libcpp/uname2c.h`, `libcpp/generated_cpp_wcwidth.h`, and libstdc++ Unicode data are not in this chunk; this report only identifies the visible input data and its local generator dependencies.
