# Chunk Research: chunk_b74e52dc01b0_0005

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 18603-23855

## Scope

This chunk is a data-only region of Unicode `UnicodeData.txt`, covering 5,253 records from code point `1084F` through `13143`. It starts in the middle of the Imperial Aramaic block at `1084F;IMPERIAL ARAMAIC LETTER AYIN` and ends in the middle of the Egyptian Hieroglyphs block at `13143;EGYPTIAN HIEROGLYPH G005`.

The records are semicolon-delimited Unicode character database rows. Every visible row has 15 fields. There are no executable functions, classes, or local control constructs in this source chunk; the effective API is the stable UnicodeData row contract consumed by GCC's Unicode generation tools.

## APIs And Data Contract

Each line exposes one Unicode scalar value and its properties in the standard `UnicodeData.txt` order:

- Code point, character name, general category, canonical combining class, bidi class, decomposition mapping, decimal digit value, digit value, numeric value, bidi mirrored flag, old name, ISO comment, simple uppercase mapping, simple lowercase mapping, and simple titlecase mapping.
- General categories present in this chunk are `Lo`, `Lu`, `Ll`, `Lm`, `Mn`, `Mc`, `Nd`, `Nl`, `No`, `Po`, `Pd`, `So`, `Sm`, `Sc`, and `Cf`.
- Bidi classes present are `L`, `R`, `AL`, `NSM`, `AN`, `ON`, and `ET`.
- The chunk contains no `<..., First>` / `<..., Last>` range marker pairs. Consumers should treat all rows in this range as explicit single-code-point records.

The GCC-side consumers visible outside this chunk are documented in `sources/gcc/contrib/unicode/README`: `UnicodeData.txt` feeds reproducible generation of `libcpp/ucnid.h`, `libcpp/uname2c.h`, and width-related data. The glibc-derived `from_glibc/unicode_utils.py` parser stores these rows in `UNICODE_ATTRIBUTES` and depends on exactly 15 semicolon-separated fields. `libcpp/makeucnid.cc` reads code point, combining class, bidi field position, and decomposition data for identifier normalization tables. `libcpp/makeuname2c.cc` reads code point and names for Unicode name-to-codepoint lookup generation.

## Content Summary

The chunk is dominated by supplementary-plane scripts and symbols:

- Right-to-left historic scripts and numerics near `1084F..10FFF`: Imperial Aramaic tail, Palmyrene, Nabataean, Hatran, Phoenician, Lydian, Sidetic, Meroitic, Kharoshthi, Old South Arabian, Old North Arabian, Manichaean, Avestan, Inscriptional Parthian, Inscriptional Pahlavi, Psalter Pahlavi, Old Turkic, Old Hungarian, Hanifi Rohingya, Garay, Rumi, Yezidi, Arabic extended devotional signs, Old Sogdian, Sogdian, Old Uyghur, Chorasmian, and Elymaic.
- Brahmic and other Indic-derived scripts from `11000..11F5A`: Brahmi, Kaithi, Sora Sompeng, Chakma, Mahajani, Sharada, Sinhala Archaic Numbers, Khojki, Multani, Khudawadi, Grantha, Tulu-Tigalari, Newa, Tirhuta, Siddham, Modi, Takri, Ahom, Dogra, Dives Akuru, Nandinagari, Zanabazar Square, Soyombo, Bhaiksuki, Marchen, Masaram Gondi, Gunjala Gondi, Tolong Siki, Makasar, and Kawi.
- Additional symbol/numeric blocks include Mongolian birga marks, Myanmar Pao and Eastern Pwo Karen digits, Warang Citi, Tamil supplementary symbols, Cuneiform and Cuneiform numeric records, Cypro-Minoan, and the beginning of Egyptian Hieroglyphs.

Category distribution in this line range is:

- `Lo`: 3,663 records.
- `Mn`: 371 records.
- `No`: 290 records.
- `Nd`: 220 records.
- `Po`: 194 records.
- `Mc`: 143 records.
- `Nl`: 111 records.
- `Lu`: 105 records.
- `Ll`: 105 records.
- Smaller categories: `So` 37, `Lm` 4, `Sc` 4, `Cf` 2, `Pd` 2, `Sm` 2.

## Control Flow

There is no runtime control flow in the file itself. The relevant processing flow comes from external generators:

1. A generator reads `UnicodeData.txt` sequentially.
2. Each visible line in this chunk is split on semicolons and validated as a 15-field record.
3. The code point hex field is converted to an integer key.
4. Name, category, combining class, bidi class, numeric fields, decomposition, and case mapping fields are stored or selectively consumed depending on the generator.
5. Empty fields are meaningful and represent absent values, not missing columns.

Important control-flow implications for this chunk:

- Sparse code point gaps are normal and must not be filled unless another Unicode data file or generator rule does so. Examples include the large gaps `11DE9 -> 11EE0`, `11FF1 -> 11FFF`, `12399 -> 12400`, `12543 -> 12F90`, and `12FF2 -> 13000`.
- Since no range marker rows appear here, the glibc-derived range expansion path for `<..., First>` and `<..., Last>` is not exercised inside the chunk.
- The final record `13143` is not the end of its script block; downstream processing must continue into following chunks for the rest of Egyptian Hieroglyph records.

## State And Invariants

State represented by this chunk is the Unicode property table for explicit scalar values in `1084F..13143`.

Notable invariants visible in the data:

- All rows have canonical combining class `0` except combining marks whose general categories are mostly `Mn` or `Mc`; the combining class field still remains numeric text.
- All rows have bidi mirrored flag `N`; this chunk contributes no mirrored characters.
- Decomposition mappings are rare: 20 records have a non-empty decomposition field. These are canonical-looking two-code-point decompositions for Kaithi, Chakma, Grantha, Tulu-Tigalari, Tirhuta, Siddham, and Dives Akuru signs.
- Simple case mappings occur only in Old Hungarian, Garay, and Warang Citi records. The chunk contains 105 uppercase and 105 lowercase letters, with 210 total records carrying simple case mapping fields.
- Numeric data is substantial: 629 records carry decimal, digit, or numeric values. Decimal digit ranges include `10D30..10D39`, `10D40..10D49`, `11066..1106F`, `110F0..110F9`, `11136..1113F`, `111D0..111D9`, `112F0..112F9`, `11450..11459`, `114D0..114D9`, `11650..11659`, `116C0..116C9`, `116D0..116E3`, `11730..11739`, `118E0..118E9`, `11950..11959`, `11BF0..11BF9`, `11C50..11C59`, `11D50..11D59`, `11DA0..11DA9`, `11DE0..11DE9`, and `11F50..11F59`.
- Two format controls are present: `110BD;KAITHI NUMBER SIGN` and `110CD;KAITHI NUMBER SIGN ABOVE`, both category `Cf`.
- Tamil supplementary signs include four currency symbols at `11FDD..11FE0`, with category `Sc` and bidi class `ET`.

## Dependencies

This chunk has no include/import dependencies of its own, but its correctness is tied to external generator assumptions:

- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` depends on the field count and stores all visible fields, including `name`, `category`, `combining`, `bidi`, `decomposition`, numeric fields, `mirrored`, and case mappings.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` consumes parsed Unicode attributes when generating UTF-8 locale/width data.
- `sources/gcc/libcpp/makeucnid.cc` depends on decomposition mappings and combining classes for normalization-related identifier tables, cross-checking decomposition code points against identifier validity flags from other input files.
- `sources/gcc/libcpp/makeuname2c.cc` depends on the character names in this chunk for name lookup generation and generated-name handling for ranges elsewhere.
- Other Unicode data files in the same directory, especially `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `DerivedGeneralCategory.txt`, `EastAsianWidth.txt`, and `NameAliases.txt`, provide related properties not encoded directly in this chunk.

## Risks

The main risk is treating this as free-form text rather than a strict Unicode database table. Removing empty trailing fields, changing semicolon counts, or normalizing names would break parsers that expect exact UnicodeData layout.

Sparse ranges are another risk. The gaps between records are intentional unassigned or externally handled code point intervals. A generator or manual analysis that assumes continuity from the first to last code point would create false characters.

The chunk begins and ends inside larger script blocks. Any per-script summary, generated-name table, width table, or identifier table that uses only this chunk would be incomplete for Imperial Aramaic and Egyptian Hieroglyphs.

The decomposition field references code points that may be defined earlier in the same chunk, later in the same chunk, or in adjacent chunks. For example, Tulu-Tigalari decompositions reference other `113xx` records, while Kaithi and Chakma decompositions reference nearby records. A chunk-local consumer must still resolve decompositions against the full UnicodeData-derived table.

Case mappings are local for Old Hungarian, Garay, and Warang Citi in this chunk, but consumers must not assume all cased scripts live entirely inside this slice. Cross-file generation must continue to merge case data from all chunks.

Numeric values include integers, large values, and fractions such as Meroitic twelfths and Kharoshthi halves. Consumers that parse only decimal integers would lose valid Unicode numeric data.

## Unresolved Cross-Chunk References

- Lines before 18603 contain the earlier Imperial Aramaic letters `10840..1084E`; this chunk starts at `1084F`.
- Lines after 23855 continue the Egyptian Hieroglyphs block from `13144` onward; this chunk ends at `EGYPTIAN HIEROGLYPH G005`.
- Decomposition targets and case mapping targets must be resolved against the full `UnicodeData.txt`, not this isolated slice.
- Derived identifier eligibility, normalization quick-checks, grapheme properties, East Asian width, and aliases are defined in separate Unicode data files and cannot be fully inferred from this chunk.
- The generated outputs named in the README, including `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`, are outside this source range, so this chunk alone cannot confirm final table compression or emitted lookup layout.
