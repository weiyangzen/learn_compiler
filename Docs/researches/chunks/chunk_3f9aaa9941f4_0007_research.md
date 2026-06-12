# Chunk Research: chunk_3f9aaa9941f4_0007

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`
Line range: 29095-34200

## Scope

This chunk is a contiguous slice of the Unicode Character Database `UnicodeData.txt`. It contains 5,106 semicolon-delimited character property records, starting at line 29095 with `145CA;ANATOLIAN HIEROGLYPH A406` and ending at line 34200 with `1D2E1;MAYAN NUMERAL ONE`. The range begins in the middle of the Anatolian Hieroglyphs block and ends near the beginning of the Mayan numeral block.

The visible records cover these major runs:

- Anatolian Hieroglyphs tail: U+145CA..U+14646, all `Lo`.
- Gurung Khema: U+16100..U+16139, including letters, vowel signs, combining signs, and decimal digits.
- Bamum supplement: U+16800..U+16A38, all `Lo`.
- Mro, Tangsa, Bassa Vah, Pahawh Hmong, Kirat Rai, Medefaidrin, Beria Erfe, and Miao script data.
- Tangut, Tangut components, Khitan small script, Kana/Hentaigana, Nushu, Duployan, shorthand format controls, and large symbol ranges around U+1CC00..U+1CFC3.
- Znamenny, Byzantine musical symbols, musical symbols, ancient Greek musical notation, Kaktovik numerals, and the first two Mayan numerals.

General category distribution in this chunk is `Lo=3261`, `So=1348`, `Mn=129`, `Mc=68`, `Nd=60`, `No=52`, `Lu=57`, `Ll=57`, `Lm=40`, `Po=18`, `Cf=12`, `Nl=3`, and `Sm=1`. Bidi classes are mostly `L=4192`, with `ON=763`, `NSM=129`, `BN=12`, and `EN=10`.

## Data API

Each line is a UnicodeData record with 15 positional fields:

`code;name;general_category;canonical_combining_class;bidi_class;decomposition;decimal;digit;numeric;bidi_mirrored;unicode_1_name;iso_comment;simple_uppercase;simple_lowercase;simple_titlecase`

The file is consumed as an authoritative data API rather than executable code. Local GCC Unicode tooling that depends on this family of data includes `sources/gcc/contrib/unicode/gen-printable-chars.py`, `gen-combining-chars.py`, `gen_wcwidth.py`, `gen_libstdcxx_unicode_data.py`, and the glibc-derived helpers under `sources/gcc/contrib/unicode/from_glibc/`. Some current scripts use Python's `unicodedata` or extracted derived-property files instead of reading `UnicodeData.txt` directly, but this file remains one of the versioned UCD inputs kept in the repository.

Fields visibly relevant in this chunk:

- General category drives printable/escape classification and script/table generation. Notable non-printable format controls are the 12 `Cf` records in the shorthand and musical-symbol ranges.
- Canonical combining class is usually `0`, but 49 records have non-zero classes: Bassa Vah tones, Pahawh Hmong tone marks, Vietnamese alternate reading marks, Duployan double mark, musical combining marks, and Greek musical combining marks.
- Bidi class distinguishes the ordinary left-to-right script data from nonspacing marks (`NSM`), boundary-neutral format controls (`BN`), other-neutral symbols (`ON`), and outlined decimal digits (`EN`).
- Decomposition mappings occur on 60 records, including Gurung Khema vowel-sign compositions, Kirat Rai vowels, outlined Latin/digit compatibility mappings, and musical-symbol decompositions.
- Numeric values occur on 115 records, covering decimal digit sets, other numeric symbols, Yangqin numeric signs including `3/2`, Kaktovik numerals, and the visible beginning of Mayan numerals.
- Simple case mappings occur for Medefaidrin and Beria Erfe uppercase/lowercase pairs. Medefaidrin has 32 uppercase and 32 lowercase records; Beria Erfe has 25 uppercase and 25 lowercase records.

## Control Flow

There is no runtime control flow inside the data file. Consumer control flow is parser-driven:

- A parser reads lines sequentially, splits on semicolons, converts the first field from hexadecimal to an integer code point, and interprets later fields by fixed position.
- Code point order is monotonically increasing but not contiguous. Consumers must tolerate gaps as unassigned or supplied by other derived data files.
- The `<Tangut Ideograph, First>` / `<Tangut Ideograph, Last>` and `<Tangut Ideograph Supplement, First>` / `<Tangut Ideograph Supplement, Last>` pairs are range sentinels. Parsers that expand UnicodeData ranges must synthesize properties across U+17000..U+187FF and U+18D00..U+18D1E rather than treating only the two sentinel lines as assigned characters.
- Singletons and compact ranges are interleaved. Tangut ideographs use sentinel pairs, while Tangut components, Khitan small script, Nushu, musical notation, and most scripts are explicit one-record-per-codepoint entries.
- Normalization-aware consumers must follow decomposition mappings recursively. Several mappings refer to earlier records in this same chunk, while outlined Latin/digit mappings reference ASCII code points outside the chunk.

## State And Invariants

The persistent state represented by the chunk is Unicode character property state for U+145CA through U+1D2E1, with large gaps between assigned ranges. Important invariants visible here:

- Every visible record has `Bidi_Mirrored=N`; no mirrored-character state is introduced in this range.
- Most records have empty legacy-name/comment and decimal/digit/numeric/case fields; consumers must distinguish empty fields from zero values.
- Decimal digits in this chunk are complete 0-9 runs for Gurung Khema, Mro, Tangsa, Pahawh Hmong, Kirat Rai, and outlined digits. The first five digit sets use bidi `L`; outlined digits use bidi `EN` and compatibility decomposition to ASCII digits.
- Medefaidrin and Beria Erfe case mappings are internally paired: capital records map to lowercase code points, and lowercase records map back to uppercase/titlecase code points.
- Combining-class state is concentrated in known mark ranges. Non-zero classes include `1`, `6`, `9`, `216`, `220`, `226`, and `230`; consumers that only test `general_category` would miss the distinction between spacing marks, nonspacing marks, and non-zero canonical combining behavior.
- The visible `Cf` records are not printable under GCC's local `gen-printable-chars.py` policy because that script treats all `C*` categories as non-printable.

## Dependencies

This chunk depends on the UnicodeData record schema and on Unicode version consistency with the other files in `sources/gcc/contrib/unicode/`, including `DerivedGeneralCategory.txt`, `DerivedCoreProperties.txt`, `DerivedNormalizationProps.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `PropList.txt`, `NameAliases.txt`, and `emoji-data.txt`.

Local generators and downstream tables depend on this kind of data in different ways:

- `gen-printable-chars.py` classifies code points by general category and excludes `C*` categories.
- `gen-combining-chars.py` classifies code points through Python `unicodedata.combining`, which corresponds to canonical combining class state represented in this file.
- `gen_wcwidth.py` delegates width data to glibc's Unicode generation scripts, which use UCD inputs from the same directory family.
- `gen_libstdcxx_unicode_data.py` reads derived UCD files to produce libstdc++ width, escape, grapheme, and Indic conjunct tables; those derived files must agree with the assignments and categories in `UnicodeData.txt`.
- The glibc-derived `unicode_utils.py` parser documents direct field extraction for `category`, `combining`, `bidi`, decomposition, numeric, mirrored, and case-mapping attributes.

## Risks And Edge Cases

The main implementation risk is treating the file as ordinary CSV or as a complete contiguous codepoint list. Empty fields are significant, semicolon positions are the contract, and gaps are meaningful.

The Tangut `<First>`/`<Last>` records are a high-risk parser case. A consumer that does not expand sentinel ranges will undercount thousands of assigned `Lo` code points and produce incorrect printable, identifier, or width behavior for Tangut ideographs.

The line range starts and ends inside logical Unicode blocks. Chunk-local summaries must not infer full block coverage for Anatolian Hieroglyphs or Mayan numerals; earlier Anatolian records and later Mayan numerals are outside this chunk.

Numeric parsing must support both integer and fractional numeric values. The Yangqin sign at U+16FF5 has numeric value `3/2`; treating numeric fields as integers only would fail on this visible record.

Compatibility decompositions such as `<font> 0041` for outlined Latin letters and `<font> 0030` for outlined digits include tags and references outside this chunk. A parser expecting plain hex codepoint lists only will mishandle these fields.

Musical-symbol records combine several tricky properties: symbol categories, canonical combining classes, spacing combining marks (`Mc`), nonspacing marks (`Mn`), format controls (`Cf` with bidi `BN`), and decompositions that reference neighboring musical code points. Any consumer generating ranges should preserve these distinctions.

Case mapping in this chunk is limited to Medefaidrin and Beria Erfe. Consumers must not extrapolate case behavior from `Lu`/`Ll` alone; the explicit simple case mapping fields are the authoritative per-record state.

## Unresolved Cross-Chunk References

The previous chunk contains the start of the Anatolian Hieroglyphs block before U+145CA, so full block coverage and any earlier block-level transition must be resolved there.

The next chunk contains the remainder of the Mayan numeral block after U+1D2E1, starting with subsequent Mayan numeral records.

Outlined Latin and outlined digit decompositions reference ASCII code points U+0041..U+005A and U+0030..U+0039, which are outside this chunk.

Derived properties for width, grapheme breaking, identifier-related behavior, and normalization exclusions are not fully inferable from this file alone; they must be reconciled with the adjacent UCD files in `sources/gcc/contrib/unicode/`.

Any final per-file report should merge this chunk with neighboring chunks before drawing conclusions about complete Unicode blocks, total generated ranges, or GCC table effects.
