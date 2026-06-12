# Chunk Research: chunk_b696b4d25668_0001

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`
Line range: 1-3376

## Scope

This chunk is the opening range of Unicode `confusables.txt` as vendored for clang-tidy's `misc-confusable-identifiers` support. It starts with Unicode metadata and license comments, then contains 2,432 mapping records from UTS #39 Version 16.0.0 dated 2024-08-14.

The content is data, not executable C++ code. Each non-comment mapping line follows the Unicode confusables table shape:

`<source code point> ; <target code point sequence> ; MA ; # display/comment metadata`

All records visible in this chunk use type `MA`. Many comments also include `#*` and trailing `->...` chains from the upstream data; the local generator ignores those comment fields.

## APIs and Data Contract

- Source data API: one source Unicode scalar value in hexadecimal maps to one or more target Unicode scalar values in hexadecimal. Examples visible in this chunk include combining marks to canonical-looking combining marks, whitespace to `0020`, punctuation to ASCII punctuation, digits to ASCII-like digits, and cross-script letters to Latin skeleton letters.
- Consumer-facing generated API: CMake runs `clang-tidy-confusable-chars-gen` over this file to produce `Confusables.inc`, which declares `ConfusableEntries[]` as sorted `{ llvm::UTF32 codepoint; llvm::UTF32 values[N]; }` records.
- Target sequences in this chunk range from one code point to six code points. The maximum visible sequence is at line 2755, mapping to `006C 0335 006C 0335 0053 0335`.
- Dense target families visible in this chunk include mappings to `0028` left parenthesis, `006C` Latin small `l`, `00B7` middle dot, `006F` Latin small `o`, `004F` Latin capital `O`, `0027` apostrophe, `0069` Latin small `i`, and Latin letters `A` through `R`.
- The chunk includes confusables for combining marks and scripts early in the file, then broad punctuation/symbol groups, then number and Latin-letter skeleton groups. The final line in this chunk is inside the `m -> rn` confusable family.

## Control Flow

There is no control flow in this file. Effective control flow is in consumers:

- The generator reads the file, skips lines starting with `#`, splits remaining lines on `;`, parses the first field as a UTF-32 source code point, parses the second field as a UTF-32 target sequence, appends a zero sentinel to each target sequence, sorts entries by source code point, and emits `Confusables.inc`.
- `ConfusableIdentifierCheck.cpp` later builds an identifier skeleton by decoding each UTF-8 code point, binary-searching `ConfusableEntries`, and replacing matching code points with their generated target sequence.
- Blank lines in this chunk are separators for readability. LLVM `SplitString` omits empty fragments, so they do not become records in the generator's line loop.

## State and Data Model

The chunk models a static Unicode skeleton mapping table:

- Source state is a single Unicode code point from the original identifier text.
- Target state is a replacement sequence of one or more Unicode code points used to form a visual skeleton.
- The `MA` status is preserved in the raw file but not represented in the generated C++ table.
- Comment-side human-readable glyphs, Unicode character names, `#*` markers, and trailing mapping chains are documentation only for the local build path.
- Generated state is process-static data in `Confusables.inc`; runtime checking does not mutate it.

Important visible groups:

- Lines 1-11: file identity, Unicode copyright/terms, UTS #39 version, and documentation URL.
- Lines 12-220: combining mark, Hebrew, Arabic, Indic, Syriac, NKO, and related accent/diacritic confusables.
- Lines 221-644: whitespace, hyphen/minus, punctuation, middle-dot, Canadian syllabics, danda, quotation mark, apostrophe, and bracket-like skeletons.
- Lines 645-1399: parenthesized/enclosed characters, bracket pairs, slashes, math operators, APL/symbols, box drawing, arrows, musical symbols, prolonged sound mark, and currency/special symbols.
- Lines 1400-1697: digit and number-like mappings, including mathematical digit styles, segmented/outlined digits, cross-script digit confusables, circled digits, telegraph date/hour symbols, and multi-code-point numeric skeletons.
- Lines 1699-3376: Latin-letter skeleton mappings from mathematical alphabets, fullwidth forms, Greek, Coptic, Cyrillic, Cherokee, Canadian syllabics, Lisu, Warang Citi, Miao, Old Italic, Carian, Deseret, Elbasan, ligatures, and accented/stroked variants through the start of `m -> rn`.

## Dependencies

- Build dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` invokes `clang-tidy-confusable-chars-gen` with this file and emits `Confusables.inc`.
- Generator dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp` depends on this exact semicolon-delimited format and on hexadecimal code point fields.
- Runtime dependency: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.cpp` includes the generated `Confusables.inc` and assumes the generated entries are sorted for `lower_bound`.
- Unicode dependency: semantics come from Unicode Security Mechanisms UTS #39 and the upstream `confusables.txt` data version named in the header.

## Risks

- The generator does not check `argc` before reading `argv[1]` and `argv[2]`, and it does not check `getAsInteger` parse results for code point fields. Malformed invocation or malformed table rows can therefore fail poorly or silently emit bad code point data.
- The check deliberately skips TR39's NFD preprocessing and final NFD reapplication. Mappings in this chunk involving combining marks and precomposed-looking forms can therefore cause false positives or missed equivalences compared with full TR39 skeleton behavior.
- Multi-code-point targets can expand identifiers substantially. Consumers assume a fixed stack buffer of 32 UTF-8 bytes per mapped code point, so any future Unicode update with longer target sequences could stress that assumption.
- The table is data-sensitive. Editing code points, target sequences, or even line formatting can change diagnostics from `misc-confusable-identifiers`.
- Some visible mappings intentionally normalize ASCII characters themselves, such as `0031 -> 006C` and `006D -> 0072 006E`. These can surprise callers expecting only non-ASCII inputs to map.
- The chunk boundary cuts through a semantic family: `m`/mathematical-small-m mappings to `rn` continue after line 3376.

## Unresolved Cross-Chunk References

- Lines after 3376 continue the `m -> rn` family and then later Latin-letter skeleton families from `s` onward; this chunk alone does not cover the complete alphabetic confusable table.
- The complete generated `Confusables.inc` shape depends on the largest target sequence across the whole file, not only this chunk.
- Full validation of warnings requires later chunks plus `ConfusableIdentifierCheck.cpp` behavior, especially context filtering and diagnostics after skeleton construction.
- Upstream Unicode update policy is outside this chunk; this range only records the vendored UTS #39 16.0.0 data visible here.
