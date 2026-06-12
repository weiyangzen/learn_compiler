# Research: sources/gcc/contrib/unicode/DerivedGeneralCategory.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_70837ace9d55_0001: lines 1-4138
- chunk_9fc8eed48cd1_0002: lines 4139-4368

## Synthesized Findings

### chunk_70837ace9d55_0001 lines 1-4138

# Chunk Research: chunk_70837ace9d55_0001

Source path: `sources/gcc/contrib/unicode/DerivedGeneralCategory.txt`
Line range: 1-4138

## Scope Summary

This chunk covers the header and most of the Unicode 17.0.0 extracted `General_Category` data file. The file is Unicode Character Database input, not executable source: each data row maps one code point or inclusive code point range to a two-letter general-category abbreviation and an explanatory comment. The chunk begins with Unicode metadata and terms-of-use pointers, then contains complete sections for `Unassigned` through `Modifier_Symbol`, and stops immediately after the first two rows of `Other_Symbol`.

The visible data is consumed by GCC's Unicode generation tooling, especially `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py`, which opens `DerivedGeneralCategory.txt`, strips comments, parses `code_points ; general_category`, and generates libstdc++ escape tables. Categories in the separator and other families are treated as escaped by that script: `Zs`, `Zl`, `Zp`, `Cc`, `Cf`, `Cs`, `Co`, and `Cn`.

## Data Format and APIs

There are no functions, classes, exported symbols, or callable APIs in this chunk. The effective API is the line-oriented UCD data contract:

- Comment and metadata lines start with `#`.
- Section headers have the form `# General_Category=<long category name>`.
- Data rows have a first field containing either a single hexadecimal code point such as `0041` or an inclusive range such as `0041..005A`.
- The second field after `;` is the canonical two-letter general-category abbreviation such as `Lu`, `Ll`, `Cn`, or `Sm`.
- Text after `#` is non-semantic for the parser in `gen_libstdcxx_unicode_data.py`, but carries count hints, reserved/noncharacter labels, or character names useful for human validation.
- Complete sections end with `# Total code points: <n>`, which is documentation/checking data rather than required by the visible parser.

The chunk identifies the file as `DerivedGeneralCategory-17.0.0.txt`, dated `2025-07-24, 00:12:50 GMT`, with Unicode terms and UAX #44 documentation references in the header.

## Covered Categories

Complete sections in this chunk:

- `Unassigned` (`Cn`), lines 16-754: reserved and noncharacter ranges, totaling 814730 code points.
- `Uppercase_Letter` (`Lu`), lines 758-1416: uppercase letters across Latin, Greek, Cyrillic, Coptic, Armenian, Georgian, Cherokee, mathematical alphabets, Adlam, and other scripts, totaling 1886 code points.
- `Lowercase_Letter` (`Ll`), lines 1420-2087: lowercase letters across corresponding scripts and phonetic extensions, totaling 2283 code points.
- `Titlecase_Letter` (`Lt`), lines 2091-2104: titlecase digraph/precomposed Greek forms, totaling 31 code points.
- `Modifier_Letter` (`Lm`), lines 2108-2190: phonetic, tone, script-specific, and superscript-like modifier letters, totaling 410 code points.
- `Other_Letter` (`Lo`), lines 2194-2734: script letters without case distinctions, including large CJK unified ideograph ranges and compatibility ideographs, totaling 141062 code points.
- `Nonspacing_Mark` (`Mn`), lines 2738-3106: combining marks, variation selectors, and related zero-advance marks, totaling 2059 code points.
- `Enclosing_Mark` (`Me`), lines 3110-3118: enclosing combining marks, totaling 13 code points.
- `Spacing_Mark` (`Mc`), lines 3122-3318: spacing vowel signs and related marks, totaling 471 code points.
- `Decimal_Number` (`Nd`), lines 3322-3397: decimal digit sets, totaling 770 code points.
- `Letter_Number` (`Nl`), lines 3401-3417: numeral letters such as Roman numerals and cuneiform numeric signs, totaling 239 code points.
- `Other_Number` (`No`), lines 3421-3496: fractions, superscripts, enclosed digits, and historical numeric systems, totaling 915 code points.
- `Space_Separator` (`Zs`), lines 3500-3510: Unicode space separators, totaling 17 code points.
- `Line_Separator` (`Zl`), lines 3514-3518: U+2028, totaling 1 code point.
- `Paragraph_Separator` (`Zp`), lines 3522-3526: U+2029, totaling 1 code point.
- `Control` (`Cc`), lines 3530-3535: C0 and C1 controls, totaling 65 code points.
- `Format` (`Cf`), lines 3539-3563: soft hyphen, directional/Arabic marks, joiners, tags, and related format controls, totaling 170 code points.
- `Private_Use` (`Co`), lines 3567-3573: BMP and supplementary private-use planes, totaling 137468 code points.
- `Surrogate` (`Cs`), lines 3577-3581: UTF-16 surrogate range U+D800..U+DFFF, totaling 2048 code points.
- `Dash_Punctuation` (`Pd`), lines 3585-3608: dash and hyphen punctuation, totaling 27 code points.
- `Open_Punctuation` (`Ps`), lines 3612-3694: opening brackets, quotes, and paired punctuation, totaling 79 code points.
- `Close_Punctuation` (`Pe`), lines 3698-3777: closing paired punctuation, totaling 77 code points.
- `Connector_Punctuation` (`Pc`), lines 3781-3790: underscores and connector marks, totaling 10 code points.
- `Other_Punctuation` (`Po`), lines 3794-3991: general punctuation, script punctuation, and signs, totaling 641 code points.
- `Math_Symbol` (`Sm`), lines 3995-4065: mathematical operators, arrows, brackets used as operators, and math alphabet operator code points, totaling 960 code points.
- `Currency_Symbol` (`Sc`), lines 4069-4093: currency signs including modern, historic, fullwidth, and Indic signs, totaling 64 code points.
- `Modifier_Symbol` (`Sk`), lines 4097-4131: spacing accents, tone bars, Greek breathing marks, kana sound marks, and emoji skin-tone modifiers, totaling 125 code points.

The `Other_Symbol` (`So`) section starts at line 4135, but this chunk only includes `00A6 ; So` and `00A9 ; So` at lines 4137-4138. Its remaining rows and total are outside the requested range.

## Control Flow

The file has no internal execution flow. The practical control flow is imposed by downstream parsers:

1. Read each line from `DerivedGeneralCategory.txt`.
2. Remove the trailing comment by splitting on `#`.
3. Accept only rows beginning with a hexadecimal code point/range followed by `;`.
4. Split the row on `;` into `code_points` and `general_category`.
5. Expand a single code point or inclusive range into a dense table or range-edge representation.
6. Apply consumer-specific policy to the category abbreviation.

In `gen_libstdcxx_unicode_data.py`, this flow starts with every Unicode scalar value marked as escaped, then overwrites ranges based on this file. Rows whose category is one of `Zs`, `Zl`, `Zp`, `Cc`, `Cf`, `Cs`, `Co`, or `Cn` keep the escaped flag true; all other visible categories set it false. The script then compresses transitions into `__escape_edges[]`.

The data file is ordered by general category, not by ascending code point across the whole file. A consumer that needs a full code-point table must merge all sections rather than assuming global sort order.

## State

The chunk is immutable source data. It does not mutate runtime state by itself, but downstream generation derives several kinds of state from it:

- A category assignment for every code point or range explicitly listed.
- Escape/non-escape state for libstdc++ format handling in `gen_libstdcxx_unicode_data.py`.
- Section totals that can be used to validate parser coverage.
- Human-readable labels that can help audit reserved ranges, noncharacters, private-use ranges, surrogate ranges, and script coverage.

Important visible state characteristics:

- The `Cn` section is very large and includes reserved ranges through U+10FFFF plus explicit noncharacter ranges.
- `Co` and `Cs` are represented as compact ranges, which means downstream code must handle high-value ranges and UTF-16 surrogate code points correctly even when producing tables over Unicode scalar values.
- Several ranges cross large supplementary-plane spans, including CJK ideographs, tags, variation selectors, mathematical symbols, private-use planes, and noncharacters.
- The first chunk line range ends mid-section, so `So` state is incomplete and must be merged with the next chunk before producing whole-file conclusions.

## Dependencies

Direct data dependencies:

- Unicode Character Database 17.0.0 extracted `DerivedGeneralCategory.txt`.
- Unicode terms of use and UAX #44 documentation referenced in the file header.
- The surrounding `sources/gcc/contrib/unicode` data set, which includes `UnicodeData.txt`, `DerivedCoreProperties.txt`, `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and other files used by adjacent generators.

Visible repository consumers and related tooling:

- `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py` directly opens `DerivedGeneralCategory.txt`, parses the rows visible here, and emits `__escape_edges[]` for libstdc++ Unicode data.
- `sources/gcc/contrib/unicode/README` documents that this file is one of the additional Unicode files needed for libstdc++ lookup tables and says it comes from `UNIDATA/extracted/DerivedGeneralCategory.txt`.
- Other Unicode scripts in the directory use related category concepts from Python `unicodedata` or `UnicodeData.txt`, but the direct file read visible in this repository is in `gen_libstdcxx_unicode_data.py`.

## Risks and Edge Cases

- The line range stops inside `Other_Symbol`; treating this chunk as a complete file would omit almost all `So` code points and the later `Initial_Punctuation` and `Final_Punctuation` sections.
- Downstream parsers that assume the file is globally sorted by code point will fail because category sections restart at low code points.
- The comments contain bracketed counts and names, but the robust contract is the semicolon-delimited code point/range and category field. Logic that depends on comment formatting is more fragile across Unicode releases.
- `Cn`, `Co`, `Cs`, `Zs`, `Zl`, `Zp`, `Cc`, and `Cf` materially affect escaping in libstdc++; an incorrect category update can change formatted-string display behavior and escaping decisions.
- Very large ranges such as `31350..33479`, `F0000..FFFFD`, `100000..10FFFD`, and `E01F0..EFFFF` require inclusive-end parsing without integer truncation.
- `Cn` includes noncharacters and reserved ranges. Consumers must not confuse "unassigned" with "invalid input byte"; this is Unicode code point classification data.
- `Cs` lists UTF-16 surrogate code points even though they are not Unicode scalar values. Consumers generating scalar-only tables need an explicit policy for those values.
- The file is generated upstream data. Local manual edits risk drifting from the Unicode version and breaking reproducibility of generated headers.

## Unresolved Cross-Chunk References

- Lines 4139-4331 complete `Other_Symbol` (`So`) and its total count; this chunk only has the first two `So` rows.
- Lines 4335-4366 contain the `Initial_Punctuation` (`Pi`) and `Final_Punctuation` (`Pf`) sections, both outside this chunk.
- Whole-file totals, final formatting, and whether all General_Category values are represented require the next chunk.
- The generated libstdc++ header produced from this data is outside this source file; downstream behavioral impact must be checked in `libstdc++-v3/include/bits/unicode-data.h` or by rerunning `gen_libstdcxx_unicode_data.py`.
- Cross-file Unicode consistency depends on matching versions of `EastAsianWidth.txt`, `DerivedCoreProperties.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and related files in the same directory.


### chunk_9fc8eed48cd1_0002 lines 4139-4368

# Chunk Research: chunk_9fc8eed48cd1_0002

Source path: `sources/gcc/contrib/unicode/DerivedGeneralCategory.txt`  
Line range: 4139-4368

## Scope

This chunk covers the end of Unicode 17.0.0 derived general-category data. It starts inside the `General_Category=Other_Symbol` section, after the first two `So` entries from the previous chunk, and then contains the complete `General_Category=Initial_Punctuation` and `General_Category=Final_Punctuation` sections through `# EOF`.

The source is declarative Unicode Character Database data, not executable code. Each data line maps one code point or inclusive code-point range to a two-letter general-category abbreviation, with the human-readable Unicode character names kept only in comments.

## APIs And Data Surface

- `So` / `Other_Symbol`: lines 4139-4329 list the remainder of the `Other_Symbol` category, from `00AE` REGISTERED SIGN through `1FBFA` ALARM BELL SYMBOL. The section total at line 4331 reports 7468 `So` code points, but this chunk contains 7466 of them because `00A6` and `00A9` are before the requested range.
- `Pi` / `Initial_Punctuation`: lines 4335-4349 contain the complete initial punctuation section. It maps 12 code points, including `00AB`, `2018`, `201B..201C`, `201F`, `2039`, and several `2E..` bracket-like punctuation characters.
- `Pf` / `Final_Punctuation`: lines 4353-4366 contain the complete final punctuation section. It maps 10 code points, including `00BB`, `2019`, `201D`, `203A`, and matching `2E..` final bracket-like punctuation characters.
- File terminator: line 4368 is `# EOF`, marking the end of the Unicode data file.

The practical API is the stable UCD text format consumed by generation scripts: `hex_or_range ; category # comment`. The comments and bracketed counts are informational; the category token before `#` is the machine-consumed field.

## Control Flow

There is no runtime control flow in this file. The relevant flow is in the generator that reads it:

- `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py` opens `DerivedGeneralCategory.txt`, strips comments with `line.split("#")[0]`, accepts lines matching a hexadecimal code point or range followed by `;`, splits the line into `code_points` and `general_category`, and calls `process_code_points`.
- `process_code_points` parses either a single hexadecimal scalar value or an inclusive `begin..end` range and writes the derived boolean value into an indexed array covering all Unicode scalar positions through `0x10FFFF`.
- The generator only distinguishes categories that should be escaped for libstdc++ formatting diagnostics: `Zs`, `Zl`, `Zp`, `Cc`, `Cf`, `Cs`, `Co`, and `Cn`. The `So`, `Pi`, and `Pf` data in this chunk therefore all set `gc_escaped = False`.
- After reading the full file, `find_edges` compresses the boolean array into `__escape_edges[]`, which is emitted into `sources/gcc/libstdc++-v3/include/bits/unicode-data.h`.
- At runtime, `std::__unicode::__should_escape_category(char32_t)` in `sources/gcc/libstdc++-v3/include/bits/unicode.h` binary-searches `__escape_edges[]` and returns the escape flag for the current code point.

## State And Dependencies

- The data depends on the Unicode 17.0.0 `DerivedGeneralCategory-17.0.0.txt` file header and the UCD property model documented by Unicode TR44.
- The surrounding GCC update workflow depends on `contrib/unicode/README`, which points maintainers to `gen_libstdcxx_unicode_data.py` for regenerating libstdc++ Unicode lookup tables.
- The generator also depends on other Unicode data files for unrelated tables, especially `EastAsianWidth.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and `DerivedCoreProperties.txt`; this chunk only affects the general-category escape table.
- The generated table is guarded by `_GLIBCXX_GET_UNICODE_DATA` and a version check in `bits/unicode-data.h`; consumers are expected to include it indirectly through libstdc++ internals such as `<format>` / `bits/unicode.h`.
- The `So` ranges in this chunk overlap with code points tested elsewhere for display width, such as emoji and symbol ranges, but display width is generated from `EastAsianWidth.txt` plus standard-mandated overrides rather than from general category alone.

## Risks And Edge Cases

- This chunk starts mid-section. A merged per-file analysis must include the two preceding `So` entries, `00A6` and `00A9`, when reconciling the `# Total code points: 7468` line for `Other_Symbol`.
- All categories in this chunk are non-escaped according to the current libstdc++ policy. If the escape policy ever changes to treat symbols or punctuation specially, this chunk becomes a large source of table transitions, especially across emoji, arrows, CJK symbols, SignWriting, and block-element ranges.
- Several ranges are very large, for example `1F400..1F6D8`, `1CD00..1CEB3`, `1D800..1D9FF`, and `2800..28FF`. Any parser bug in inclusive range handling would affect hundreds of generated table entries at once.
- The generator trusts the UCD format and ignores the human-readable counts in comments. Incorrect bracket counts or character names would not be detected by the current parsing logic.
- `FFFD` REPLACEMENT CHARACTER is classified here as `So`, so the generated escape-category table will not escape it based on general category. Any desired special handling for replacement characters would need to come from another rule, not this file's current category policy.
- The `Pi` and `Pf` sections are small but semantically paired. A future Unicode update that adds only one side of a punctuation pair would be faithfully represented here, but higher-level quote/bracket logic should not assume one-to-one pairing from this file alone.
- The line `# EOF` is a comment to the parser. If future tooling assumes physical end of file instead of this marker, behavior is unchanged; if tooling requires the marker, truncation after line 4367 would need detection elsewhere.

## Unresolved Cross-Chunk References

- The `Other_Symbol` section header and first two `So` records are immediately before this range and must be merged with this chunk to describe the full category.
- Earlier sections define all other general categories and are required to understand the full set of transitions emitted into `__escape_edges[]`.
- The actual generated `__escape_edges[]` entries corresponding to the transitions around this chunk are in `sources/gcc/libstdc++-v3/include/bits/unicode-data.h`, not in the data file itself.
- Display-width behavior for many `So` code points in this chunk depends on `EastAsianWidth.txt` and hard-coded C++ standard ranges in `gen_libstdcxx_unicode_data.py`, so width implications cannot be concluded from this chunk alone.
- Grapheme-cluster behavior for emoji and signs listed here depends on `GraphemeBreakProperty.txt`, `emoji-data.txt`, and later generator phases, not on the general category records visible in this chunk.

