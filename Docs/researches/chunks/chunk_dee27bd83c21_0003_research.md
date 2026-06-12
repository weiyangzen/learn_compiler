# Chunk Research: chunk_dee27bd83c21_0003

Source path: `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/confusables.txt`  
Line range: 6372-9685

## Scope

This chunk is the final chunk of Unicode TR39 `confusables.txt` as vendored for clang-tidy's `misc-confusable-identifiers` check. It starts at a blank separator before Hangul mappings, continues through the end of the data table, and ends with the file-level count marker `# total: 6355`.

The range contains data records only. There are no C/C++ functions, classes, macros, includes, build rules, or executable branches in this file chunk. Each non-comment record has the Unicode confusable mapping form:

`<source code point> ; <skeleton code point sequence> ; MA # comments`

All parsed records visible here use the `MA` type. The comments preserve rendered characters, Unicode names, and sometimes an additional skeleton trace after a second `#`. Lines with `#*` comments mark mappings that Unicode annotates specially in the source data, but the local generator treats them the same as other records.

## APIs And Exports

This text file exports no symbols by itself. Its effective API is the table input consumed by `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp`, which emits `Confusables.inc` for `ConfusableIdentifierCheck.cpp`.

Data exported by this chunk includes:

- Hangul jamo and compatibility-jamo mappings from line 6373 through the early 7000s. These normalize conjoining jamo, jongseong/final consonants, compatibility Hangul letters, extended Hangul-A/B forms, and vowel composites into one or more skeleton code points.
- Hangul mappings that deliberately use CJK ideograph `4E28` and Katakana-Hiragana prolonged sound mark `30FC` as skeleton pieces for visually similar vertical strokes and long-vowel marks. Examples include Hangul vowel composites such as `1162`, `1164`, `1166`, `1168`, `116B`, `1170`, and later `119*`/`D7B*` entries.
- Script-specific tail mappings before the main CJK block: one Katakana-to-Hiragana mapping for `30D8 -> 3078`, APL/symbol-to-Masu-mark mappings, Yi radical-to-syllable mappings, Lisu/Miao/Deseret visual mappings, Pau Cin Hau tone decompositions, Carian/symbol mappings, Osmanya/Old Persian/Ugaritic/Cuneiform/Meroitic/Egyptian/Hangzhou examples.
- A large CJK section mapping CJK compatibility ideographs, Kangxi radicals, CJK radicals/strokes, simplified radical forms, and selected unified ideograph variants to canonical CJK unified ideograph skeletons.
- End-of-file total marker `# total: 6355`, which documents the full upstream table's record count, not just this chunk's count.

Approximate chunk composition from local inspection: 1817 non-comment records in this range, 327 records with `#*` comments, about 401 lines mentioning Hangul, about 1413 lines mentioning CJK, about 211 mentioning Kangxi radicals, and about 1002 mentioning CJK compatibility ideographs.

## Control Flow

There is no runtime control flow in this chunk. The relevant processing flow is external:

1. `BuildConfusableTable.cpp` reads this file from the path passed by the build system.
2. It splits input into lines, skips lines beginning with `#`, splits remaining lines on semicolons, parses the left-hand source code point and right-hand skeleton code point sequence as hexadecimal UTF-32 values, appends a zero sentinel to each skeleton sequence, sorts all entries, and writes a C++ initializer array named `ConfusableEntries`.
3. `ConfusableIdentifierCheck.cpp` includes generated `Confusables.inc`; its `skeleton(StringRef Name)` function decodes each UTF-8 identifier code point, binary-searches `ConfusableEntries`, and replaces mapped code points with the generated skeleton sequence.

Within this data chunk, ordering is mainly upstream/generated-file structure rather than lookup order, because the generator sorts entries after parsing. The order still matters for reproducible review and for detecting accidental upstream table drift. Blank lines are used as visual separators and are ignored by the parser only if they are part of the split input behavior; non-comment malformed nonblank lines would be parser failures.

## State And Data Model

The state represented here is the latter part of the Unicode confusable skeleton mapping table used to compare C/C++ identifiers for visual similarity.

Each data row models:

- A source Unicode scalar value in uppercase hexadecimal.
- One or more destination skeleton scalar values, also uppercase hexadecimal and space-separated.
- A mapping status field, `MA`, which is parsed only as an unused third semicolon-separated field by the local generator.
- Human-readable comments with rendered source/destination glyphs, Unicode names, and optional skeleton derivation traces.

Important data families in this range:

- Hangul choseong/jongseong compatibility: Many compatibility Hangul letters and final consonants map to normalized leading-consonant jamo sequences. For example, final or compatibility forms of composite consonants map to `1100`, `1102`, `1103`, `1105`, `1106`, `1107`, `1109`, `110B`, and related decomposed sequences.
- Hangul vowel composites: Jungseong and compatibility vowel forms map to normalized jamo or mixed skeletons. Some vowel skeletons use CJK vertical stroke `4E28` instead of Hangul `1175` for visual equivalence with a bare vertical line, which ties this Hangul block into later CJK radical/stroke mappings.
- CJK radical/stroke families: Kangxi radicals `2F00`-style entries, CJK radicals `2E80`-style entries, and CJK strokes `31D*` map to corresponding CJK unified ideographs such as `4E28`, `4E59`, `5200`, `529B`, `53E3`, and many others.
- CJK compatibility ideographs: Most of the chunk after the Hangul section maps `F900`/`FAxx`/`2F8xx`-style compatibility ideographs to unified ideographs, including high-plane compatibility forms and CJK Extension code points.
- Variant unified ideographs: Some mappings are between ordinary CJK unified ideographs, not only compatibility blocks, where Unicode's confusable skeleton chooses one form as the representative. Examples in this chunk include mappings such as `5002 -> 4F75`, `503C -> 5024`, `555F -> 5553`, `58EB -> 571F`, and similar variant pairs throughout the CJK section.
- Multiple sources per skeleton: Many skeletons have several source rows mapping to the same target, such as radicals plus compatibility ideographs mapping to one CJK unified ideograph, or multiple compatibility forms mapping to one target.

The chunk's final `# total: 6355` is comment data for upstream table accounting. It is not consumed as a mapping by the generator because comment lines are skipped.

## Dependencies

Local dependencies visible from repository references:

- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/CMakeLists.txt` wires `ConfusableTable/confusables.txt` into generation of `Confusables.inc` with the `clang-tidy-confusable-chars-gen` host tool.
- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp` defines the parser and generated array shape. It depends on semicolon-separated fields, hex code points, and destination code point sequences that can be converted later from UTF-32 to UTF-8.
- `sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.cpp` includes `Confusables.inc` and relies on sorted entries for `llvm::lower_bound`.
- GN and Bazel overlays also reference this same input to generate or package `Confusables.inc`.
- Upstream Unicode TR39/UTS #39 defines the file format and intended skeleton semantics. The file header outside this chunk says this vendored copy is Unicode Security Mechanisms version 16.0.0 dated 2024-08-14.

This chunk has no local include directives and no direct code-level dependencies within the text file itself.

## Risks And Fragility

- The generator is intentionally simple and parses only the first two semicolon-separated fields. It ignores `MA`, `#*`, Unicode names, and trace comments, so any semantic distinction in those annotations is lost for clang-tidy.
- Because the generator sorts entries after parsing, accidental duplicate source code points across chunks would produce duplicate generated entries. Lookup uses binary search against sorted entries and would observe one duplicate position, but duplicate behavior is not explicitly guarded in this chunk.
- Destination skeleton sequences can be multi-code-point and can include visually chosen representatives from other scripts, especially Hangul-to-CJK `4E28` and Hangul-to-`30FC`. Reviewers must not assume skeletons are canonical Unicode normalization decompositions.
- `ConfusableIdentifierCheck.cpp` notes that clang-tidy skips TR39's NFD normalization steps. For mappings in this chunk that depend on decomposed Hangul or compatibility forms, missing normalization can create false positives or missed equivalences relative to the full TR39 algorithm.
- CJK mappings dominate this chunk and include compatibility ideographs, radicals, strokes, simplified radicals, and selected unified variants. A small table edit can materially change which identifiers are considered confusable, especially for projects using CJK identifiers.
- The data contains non-ASCII rendered glyph comments. Tooling that rewrites encodings, strips comments, or mishandles bidirectional/zero-width formatting could make manual review difficult even if parsed code points remain intact.
- The EOF `# total: 6355` can become stale if records are added or removed. The generator does not validate it, so stale totals are a human/release-process risk rather than a build failure.
- Blank lines are common. The current generator splits and parses every non-`#` line; if an actually empty line is passed through as a line with fewer than two semicolon fields, the tool would report a parse failure. The existing vendored file evidently works in its build context, but line-splitting behavior is part of that assumption.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the overall file. Earlier chunks contain the file header, version/date/license comments, and the preceding confusable records needed to understand full-table coverage and the meaning of `# total: 6355`.
- The first record in this chunk continues the Hangul section from the previous chunk. The previous chunk is needed to identify where the Hangul block begins and whether any leading consonant families were split before `11FA -> 1100 1102`.
- The full set of duplicate-target groups and any duplicate-source validation require all chunks after generator sorting, not just this line range.
- The behavior of generated `Confusables.inc` should be checked in the build output or by running `clang-tidy-confusable-chars-gen`; this chunk report did not generate or inspect the produced include file.
- Whether these Unicode 16.0.0 mappings are still current relative to upstream `latest/confusables.txt` is outside this chunk. The merged report should decide whether freshness matters for the repository snapshot.
