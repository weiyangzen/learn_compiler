# Chunk Research: chunk_5d06ef365510_0001

Source path: `sources/gcc/contrib/unicode/UnicodeData.txt`  
Line range: 1-4569

## Scope

This chunk covers the first 4,569 records of `UnicodeData.txt`, from `0000;<control>` through `1410;CANADIAN SYLLABICS WII`. The visible code point span is `U+0000` to `U+1410`, with gaps where Unicode has no assigned scalar values in this file. The chunk includes Basic Latin, Latin-1 Supplement, Latin Extended blocks, IPA/spacing modifier/combining marks, Greek, Cyrillic, Armenian, Hebrew, Arabic-family blocks, several Indic scripts, Thai/Lao/Tibetan/Myanmar/Georgian/Hangul Jamo, Ethiopic, Cherokee, and the start of Unified Canadian Aboriginal Syllabics.

`UnicodeData.txt` is not executable source. It is a semicolon-delimited Unicode Character Database input consumed by local table generators under `sources/gcc/contrib/unicode/` and `sources/gcc/libcpp/`.

## Record Format and Data Surface

Each visible line follows the standard 15-field UnicodeData layout:

1. code point
2. character name
3. general category
4. canonical combining class
5. bidirectional class
6. decomposition mapping
7. decimal digit value
8. digit value
9. numeric value
10. mirrored flag
11. Unicode 1.0 name
12. ISO comment
13. uppercase mapping
14. lowercase mapping
15. titlecase mapping

Observed in this chunk:

- 4,569 total records.
- No `, First>` / `, Last>` range markers appear in lines 1-4569.
- General categories include control (`Cc`), format (`Cf`), letters (`Lu`, `Ll`, `Lt`, `Lm`, `Lo`), marks (`Mn`, `Mc`, `Me`), numbers (`Nd`, `No`), punctuation, symbols, and separators.
- The largest categories in this slice are `Lo` with 1,894 records, `Ll` with 622, `Mn` with 616, and `Lu` with 594.
- Bidirectional classes include `L`, `R`, `AL`, `AN`, `NSM`, `BN`, `EN`, `ON`, and separator classes. This matters for consumers that use field 5 directly or keep it in parsed attribute state.
- 482 records contain decomposition mappings.
- 190 records carry decimal digit values, 202 carry digit values, and 264 carry numeric values.
- 549 records have lowercase mappings and 595 have titlecase mappings. No records in this slice have an uppercase mapping field populated in field 13, because lowercase/titlecase records point back to uppercase, while uppercase records point forward through field 14.

## APIs and Consumers

The data in this chunk is consumed by the repository's Unicode generation tooling rather than directly exposing functions.

- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py` parses every line into `UNICODE_ATTRIBUTES`. Its `fill_attribute` function maps all 15 fields into named attributes such as `category`, `combining`, `bidi`, `decomposition`, `numeric`, `upper`, `lower`, and `title`.
- `sources/gcc/contrib/unicode/from_glibc/utf8_gen.py` reads `UnicodeData.txt` lines to generate glibc-style UTF-8 charmap and width data. For this chunk, the important visible behavior is:
  - control characters named `<control>` may use the old Unicode 1.0 name from field 11 in charmap output;
  - `Mn` and `Me` records, and records whose bidi field is `NSM`, become zero-width candidates in `process_width`;
  - no range expansion path is triggered by this chunk because there are no `First`/`Last` records.
- `sources/gcc/libcpp/makeucnid.cc` reads `UnicodeData.txt` for identifier-related normalization tables. From each line it extracts the code point, canonical combining class, and canonical decomposition mapping. It ignores compatibility decompositions that begin with `<...>`.
- `sources/gcc/libcpp/makeuname2c.cc` reads names from `UnicodeData.txt` to produce name-to-code-point mappings, with special handling for generated ranges elsewhere in the full file and supplemental aliases from `NameAliases.txt`.
- `sources/gcc/contrib/unicode/README` describes this file as one of the authoritative Unicode input files for regenerating `libcpp/ucnid.h`, `libcpp/uname2c.h`, and `libcpp/generated_cpp_wcwidth.h`.

## Control Flow Implied by This Chunk

For parser/generator control flow, this slice is straightforward line-by-line data:

- The file readers iterate from line 1 onward, parse the hexadecimal code point before the first semicolon, and then skip or consume fields by delimiter position.
- Since there are no range sentinels in this chunk, range state such as `fields_start` in `unicode_utils.py` and `utf8_gen.py` should remain empty after each normal record.
- Surrogate-specific branches do not apply here; this chunk ends before the UTF-16 surrogate area.
- `makeucnid.cc` will store nonzero canonical combining classes for many mark records, especially combining marks and script viramas. Those values later drive normalization and canonical ordering checks.
- `makeucnid.cc` will skip compatibility decompositions such as `<noBreak> 0020`, `<compat> ...`, `<super> ...`, and similar tagged decompositions, but will retain canonical decompositions such as Greek, Indic, Tamil, Hebrew, Tibetan, and other decomposed letter/sign forms.
- `utf8_gen.py` will treat `U+0000`-`U+001F` and `U+007F`-`U+009F` as named control entries, using old-name fallback where field 11 is present.

## State Encoded in the Chunk

The chunk contributes several kinds of generated-table state:

- Character identity: names for all assigned records from `U+0000` through `U+1410`, including old Unicode 1.0 names for many control or renamed characters.
- Classification state: general categories used by identifier, width, and name generation logic.
- Combining state: canonical combining classes, including many `230`, `220`, `9`, and script-specific values for combining marks and viramas.
- Bidirectional state: left-to-right, right-to-left, Arabic-letter, Arabic-number, nonspacing-mark, boundary-neutral, and other bidi classes.
- Numeric state: ASCII, Arabic-Indic, extended Arabic-Indic, NKo, Devanagari, Bengali, Gurmukhi, Gujarati, Oriya, Tamil, Telugu, Kannada, Malayalam, Thai, Lao, Tibetan, Myanmar, Ethiopic, and other number records visible in this slice.
- Case-mapping state: Latin, Greek, Cyrillic, Armenian, Georgian-related, Cherokee, and other case pairs. Some mappings point outside this chunk, especially Cherokee uppercase records that map to lowercase code points in later Unicode ranges such as `AB70`-`ABBF`.
- Width state: many `Mn`/`Me` marks and `NSM` bidi records are zero-width candidates for generated wcwidth tables; most other records default to width 1 unless overridden by external width data.

## Dependencies

This chunk's interpretation depends on:

- The UnicodeData 15-field schema. Field order is semantically significant; local consumers do positional parsing.
- `DerivedCoreProperties.txt`, used with this file for identifier and default-ignorable processing.
- `DerivedNormalizationProps.txt`, used with canonical decomposition and combining class data in normalization-related identifier tables.
- `EastAsianWidth.txt`, used with this file for width generation.
- `HangulSyllableType.txt`, used by width generation for Hangul jamo behavior.
- `NameAliases.txt`, used by `makeuname2c.cc` and potentially relevant to control entries whose primary name is `<control>`.
- `ucnid.tab`, which constrains which code points and decompositions are considered useful for supported language versions in `makeucnid.cc`.

## Risks and Edge Cases

- The file is positional data. Any added, removed, or extra semicolon in this chunk would shift fields and break local parsers or silently corrupt generated tables.
- `makeucnid.cc` uses a fixed decomposition buffer of four code points and fails when more than two decomposition code points are parsed for canonical decompositions. This chunk contains many decompositions but visible canonical decompositions are short enough for that logic; compatibility decompositions are skipped.
- Compatibility decompositions are intentionally ignored by `makeucnid.cc`. Consumers expecting NFKC-like behavior must account for external logic rather than assuming all decomposition field contents are used.
- `<control>` records rely on old-name fallback in `utf8_gen.py`. Entries without a usable old name may need `NameAliases.txt` to produce human-friendly aliases in other contexts.
- The chunk contains many nonspacing marks whose width and normalization behavior is sensitive to field 3, field 4, and field 5. Misclassifying `Mn`, `Me`, or `NSM` records would affect generated wcwidth and identifier normalization tables.
- Several visible case mappings point outside the line range. A chunk-local analysis cannot validate those targets without later chunks.
- The chunk ends in the middle of the Canadian Syllabics block. Any per-block conclusions for that script are incomplete until subsequent lines are inspected.

## Unresolved Cross-Chunk References

- Cherokee uppercase records around `U+13A0`-`U+13EF` include lowercase mappings to `U+AB70`-`U+ABBF`, outside this chunk.
- This chunk begins the Canadian Syllabics block at `U+1400` and stops at `U+1410`; the rest of that block is in a later chunk.
- Full validation of Unicode generated ranges is outside this chunk because range markers such as CJK, Hangul syllables, private-use, and surrogate ranges appear later in the file.
- Full name alias behavior cannot be resolved from this file slice alone because aliases are stored in `NameAliases.txt`.
- Width results cannot be determined solely from this chunk because full wcwidth generation also depends on `EastAsianWidth.txt`, `DerivedCoreProperties.txt`, and `HangulSyllableType.txt`.
- Identifier eligibility cannot be determined solely from this chunk because `makeucnid.cc` combines this data with `ucnid.tab`, `DerivedNormalizationProps.txt`, and `DerivedCoreProperties.txt`.
