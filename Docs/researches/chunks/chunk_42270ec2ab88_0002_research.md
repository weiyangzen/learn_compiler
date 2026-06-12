# Chunk Research: chunk_42270ec2ab88_0002

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`  
Line range: 3377-6371

## Scope

This chunk is a Unicode TR39 `confusables.txt` data slice used by clang-tidy's `misc-confusable-identifiers` check. It contains table rows only, not executable C++ code. Each data row maps one source Unicode code point to a skeleton/prototype sequence:

`<source hex> ; <target hex sequence> ; MA # human-readable comment`

Within this range there are 2,995 physical lines: 2,106 data rows and 889 blank separator lines. There are no standalone comment/header lines in the chunk. The range starts in the middle of the Latin `m`/`rn` equivalence group and ends in the middle of early Hangul decomposition rows.

The chunk covers mappings for Latin/math styled letters and symbols, Cyrillic, Armenian, Hebrew, Arabic presentation forms and ligatures, Indic scripts, Southeast Asian scripts, Runic/Old Hungarian, and the beginning of Hangul compatibility/jamo mappings. Many rows normalize visually related styled letters to ASCII letters, but many others normalize to non-ASCII skeletons or multi-codepoint sequences.

## APIs And Data Contract

The "API" exported by this text is the row format consumed by `clang-tidy-confusable-chars-gen` in `ConfusableTable/BuildConfusableTable.cpp`:

- The first semicolon-separated field is a hexadecimal UTF-32 source code point.
- The second field is one or more hexadecimal UTF-32 target code points.
- The third field is the table type, consistently `MA` in this chunk.
- The trailing `#` comments are descriptive metadata and alternate skeleton breadcrumbs; the current generator ignores them after splitting fields.

Important table surfaces visible in this chunk:

- Lines 3377-3393 finish part of the `m` to `rn` skeleton group, including mathematical styled small `m`, Ahom KA, mill sign, and stroked/hooked/tilde variants.
- Lines 3397 onward cover `s`, `S`, `t`, `T`, `u`, `U`, `v`, `V`, `w`, `W`, `x`, `X`, `y`, `Y`, `z`, and `Z` skeleton groups, with many mathematical alphanumeric, fullwidth, Cherokee, Warang Citi, Deseret, Lisu, Cyrillic, Greek, and symbol sources.
- Lines around 4000-4304 include dense Cyrillic-to-Cyrillic or Cyrillic-to-Latin-looking mappings, including decompositions using combining marks such as comma below and overlays.
- Lines around 4305-4397 transition through Armenian and Hebrew letters and ligatures, including Armenian ligature expansions and Hebrew presentation forms.
- Lines around 4405-5300 are heavily Arabic, including Arabic presentation forms, mathematical Arabic letters, and multi-letter ligatures. Two rows include explicit spaces in the target skeleton: `FDFB` at line 4558 and `FDFA` at line 4870.
- Lines around 5300-5899 include Devanagari, Bengali, Tirhuta, Gurmukhi, Gujarati, Tamil, Telugu, Kannada, Malayalam, Sinhala, Thai, Lao, Tibetan, Myanmar, Khmer, and related Indic/Southeast Asian sign and letter confusables.
- Lines 5900-6364 include Runic, Old Hungarian, symbols, and supplementary-plane letters/symbols that map to Runic or related skeletons.
- Lines 6366-6371 begin Hangul compatibility and jamo mappings, ending with `11A9`, `3132`, and `1101` mapping to doubled choseong kiyeok.

The generator sorts all parsed entries by source code point before emitting `Confusables.inc`, so the physical order in this source file is for Unicode table organization, not lookup order in the compiled check.

## Control Flow

There is no runtime control flow in this chunk. Its effective build/runtime flow is:

1. `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` invokes `clang-tidy-confusable-chars-gen` with this `confusables.txt`.
2. `BuildConfusableTable.cpp` reads the whole file, skips lines starting with `#`, splits non-comment lines on semicolons, parses UTF-32 code points, appends a zero sentinel to each target sequence, sorts entries, and writes `Confusables.inc`.
3. `ConfusableIdentifierCheck.cpp` includes `Confusables.inc` as a sorted array of `{ codepoint, values[N] }`.
4. `skeleton(StringRef Name)` decodes each UTF-8 identifier code point, binary-searches the generated table, and appends either the mapped skeleton sequence or the original UTF-8 bytes.
5. End-of-translation-unit analysis groups declarations by skeleton and diagnoses distinct identifiers that collide in relevant declaration contexts.

This chunk affects the binary-search table contents and also the fixed target-array width. The longest target sequence observed here is the Arabic `FDFA` ligature at line 4870 with 18 target code points before the generator's sentinel.

## State And Invariants

- This chunk defines no mutable program state. It contributes static data to the generated `ConfusableEntries[]` table.
- Every nonblank row in this line range must remain parseable as at least two semicolon-separated fields. Blank lines are accepted by the current generator only if the split behavior yields enough fields; this file's existing format is therefore part of the practical contract.
- The first field must fit in UTF-32 and must be unique after whole-file sorting for deterministic lookup behavior. Duplicate source code points would produce ambiguous lower-bound lookup semantics.
- The second field may contain a single code point or a sequence. In this chunk, 913 rows have multi-codepoint targets, 890 distinct target sequences appear, and 128 rows are marked in comments with `#*`.
- Target sequences are not restricted to ASCII. They include combining marks, Arabic and Indic marks, Hebrew/Armenian letters, Runic letters, Hangul jamo, spaces, and supplementary-plane relationships.
- Combining-mark targets are common. Examples include overlays for stroked Latin-like letters, Arabic small high marks such as `06DB`, Indic viramas, and script-specific vowel signs.
- Comments after the second `#` often show transitive or alternate skeleton hints such as `# ->m->`, `# ->շ->`, or Arabic presentation-form equivalents. The current generator does not consume these hints; only the explicit target field controls compiled behavior.

## Dependencies

- `BuildConfusableTable.cpp` supplies the parser and code generator for this source data.
- `misc/CMakeLists.txt` wires `ConfusableTable/confusables.txt` into the `Confusables.inc` custom command and makes `clangTidyMiscModule` depend on `genconfusable`.
- `ConfusableIdentifierCheck.cpp` consumes the generated table in the local `skeleton()` function used by `misc-confusable-identifiers`.
- LLVM support dependencies include `MemoryBuffer`, `StringRef` splitting/trimming, UTF conversion helpers, sorting, and `SmallVector`.
- The source data is derived from Unicode Security Mechanisms for UTS #39, version 16.0.0, with the file header outside this chunk showing date `2024-08-14`.
- Correct semantics depend on the rest of `confusables.txt`; skeleton collision behavior is whole-file, not chunk-local.

## Risks

- Chunk boundaries split semantic groups. The preceding lines 3371-3376 contain earlier `m` to `rn` rows, and following lines 6373 onward continue Hangul decompositions. A merged report must not treat this chunk as a self-contained table section.
- The current clang-tidy skeleton implementation intentionally skips TR39 NFD normalization steps. Rows in this chunk that use combining marks or decomposed targets can therefore produce false positives or missed equivalences relative to the full TR39 skeleton algorithm.
- The generated UTF-8 conversion buffer in `skeleton()` is fixed at 32 bytes. The 18-codepoint `FDFA` target at line 4870 is a visible stress case because its UTF-8 expansion can exceed small assumptions if similar long mappings grow in future Unicode data.
- Rows with spaces in targets (`FDFB`, `FDFA`) mean skeletons are not always identifier-like strings. This is acceptable for collision keys but can surprise tools that assume skeletons only contain letters or marks.
- Bidirectional and right-to-left scripts dominate the Arabic/Hebrew portion. The source text includes visually confusing directionality in comments, although no explicit `200E`, `200F`, or `061C` target code points were observed in this chunk.
- Any manual edit to hexadecimal fields changes clang-tidy diagnostics globally. A single wrong mapping can introduce false alarms or hide real confusable identifiers across C/C++ projects.
- The generator ignores parse errors from `getAsInteger`; malformed hex could silently become zero-valued entries unless surrounding LLVM behavior changes or caller checks are added.
- The table is sorted after parsing, so source order mistakes may not be visible in generated output; validation should check duplicate source keys, malformed rows, and generated array width.

## Unresolved Cross-Chunk References

- Lines before 3377 are required to complete the `m`/`rn` group and to understand whether all Latin/math styled `m` variants are covered.
- Lines after 6371 are required to complete the Hangul compatibility and jamo decomposition groups that start at the end of this chunk.
- Whole-file analysis is needed to detect duplicate source code points, target sequences introduced earlier/later, and the actual maximum target width used for `Confusables.inc`.
- Consumer behavior also depends on identifiers that appear in C/C++ ASTs, declaration-context filtering, and skipped Unicode normalization in `ConfusableIdentifierCheck.cpp`, none of which are visible in the data file chunk itself.
- Unicode update policy and provenance are established by the file header and external Unicode TR39 data, outside this line range.
