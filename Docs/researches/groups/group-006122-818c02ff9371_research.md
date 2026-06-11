## `sources/llvm-project/clang/unittests/Format/NumericLiteralCaseTest.cpp`
- Purpose: regression/behavior test suite for clang-format’s numeric literal case normalization across prefixes, hex digits, exponent markers, suffixes, range formatting, disabled regions, and underscore-separated literals in non-C++ languages.
- Important symbols/config: `NumericLiteralCaseTest : FormatTestBase`; `Style.NumericLiteralCase.{Prefix, HexDigit, ExponentLetter, Suffix}` with `FormatStyle::NLCS_{Leave,Upper,Lower}`; `Style.Language` switched to `LK_CSharp`, `LK_Java`, `LK_JavaScript`.
- Coverage highlights: binary/octal/hex prefixes, floating-point suffix cartesian product over all listed C++23 suffixes, user-defined literals left untouched, `// clang-format off/on` exclusion, and JavaScript-specific `0o`/`0O` handling.
- Dependencies: `FormatTestBase.h`, LLVM `StringRef`, `std::array`, and formatter helpers `getLLVMStyle()` / `verifyFormat(...)`.
- Integration role: validates formatter token classification and rewrite rules rather than parser semantics; especially useful for guarding multi-language numeric formatting behavior.
- Risks: tests are heavily example-driven, so unsupported literal forms or language-specific edge cases may still be untested; comments indicate intentional exemptions for user-defined literals and disabled regions that could mask overly broad rewrites.
- Study notes: the file effectively documents the intended transformation matrix for `NumericLiteralCase`; reading by test name gives the formatter contract more clearly than implementation likely would.

## `sources/llvm-project/clang/unittests/Format/NumericLiteralInfoTest.cpp`
- Purpose: unit-tests the literal scanner/parsing helper `NumericLiteralInfo`, specifically its positional metadata for base marker, decimal point, exponent letter, and suffix start.
- Important symbols/config: `NumericLiteralInfo("...")`; `verifyInfo(...)`; `npos = llvm::StringRef::npos`; optional separator argument `('_')` to support underscore-separated literals.
- Coverage highlights: decimal/octal/binary/hex integers, decimal and hexadecimal floating literals, signed exponents, suffixes like `F128`, and mixed underscore cases.
- Dependencies: private header `../../lib/Format/NumericLiteralInfo.h` and `gtest`.
- Integration role: this is a low-level correctness gate for the formatter features tested more broadly in `NumericLiteralCaseTest.cpp`; if these positions are wrong, later case-rewrite logic will target wrong spans.
- Risks: only position fields are asserted; tests do not show validation of malformed literals, language mode differences, or full token classification beyond these offsets.
- Study notes: the expected offsets reveal the internal model: the parser records landmark indices instead of reconstructing semantic components, which is a compact API for downstream formatting passes.

## `sources/llvm-project/clang/unittests/Format/ObjCPropertyAttributeOrderFixerTest.cpp`
- Purpose: exercises Objective-C `@property(...)` attribute reordering and configuration parsing for `ObjCPropertyAttributeOrder`.
- Important symbols/config: `ObjCPropertyAttributeOrderFixerTest : FormatTestBase`; macros `CHECK_PARSE` / `FAIL_PARSE`; `Style.Language = LK_ObjC`; `Style.ObjCPropertyAttributeOrder = {...}`; helper `annotate(...)` via `TestLexer`.
- Coverage highlights: parser acceptance of configured attribute lists, stable reordering of known attributes, attributes with values (`getter=...`), unspecified attributes moved to the back, duplicate attributes preserved best-effort, macro-definition contexts, all known built-in ObjC property attributes, and “do not reorder when comments are present”.
- Dependencies: formatter fixer header `ObjCPropertyAttributeOrderFixer.h`, `FormatTestBase.h`, `TestLexer.h`, allocator/buffer plumbing for tokenization.
- Integration role: validates both YAML-style configuration ingestion and token-level rewrite behavior of a specialized Objective-C formatting pass.
- Risks: behavior intentionally stops when comments appear around attributes, so comment-heavy properties may remain inconsistent; tests show best-effort handling for duplicates rather than strict normalization.
- Study notes: ordering is explicitly user-configured, not hardcoded; stable treatment of unknown attributes matters because the fixer must preserve source meaning in extension-heavy Objective-C codebases.

## `sources/llvm-project/clang/unittests/Format/QualifierFixerTest.cpp`
- Purpose: exhaustive test suite for qualifier alignment/reordering (`const`, `volatile`, `static`, `inline`, etc.) in clang-format, including config parsing, token classification, templates, macros, comments, disabled regions, ranges, and language corner cases.
- Important symbols/config: `QualifierFixerTest : FormatTestBase`; `LeftRightQualifierAlignmentFixer::getTokenFromQualifier`; `Style.QualifierAlignment = QAS_{Left,Right,Custom}`; `Style.QualifierOrder`; helpers `prepareLeftRightOrderingForQualifierAlignmentFixer`, `isConfiguredQualifierOrType`, `isQualifierOrType`; shared `ReplacementCount`.
- Coverage highlights: invalid/duplicate/missing config rejection, left/right/custom ordering, function qualifiers vs type qualifiers, templates and dependent names (`typename`, `::template`), pointers-to-members, constrained templates, C++11 attributes, pointer nullability keywords, preprocessor boundaries, `clang-format off`, range-limited formatting, and “no-op” cases where replacements must remain zero.
- Dependencies: `QualifierAlignmentFixer.h`, `FormatTestBase.h`, `TestLexer.h`, clang token kinds (`tok::...`), lexer/annotator infrastructure.
- Integration role: this is a contract suite for one of the more syntax-sensitive formatter passes; it probes whether qualifier movement respects token roles, comments, macro-likeness, and non-type contexts.
- Risks: very high combinatorial surface; despite broad coverage, correctness depends on subtle token classification, so regressions can hide in contexts not represented here. Some behavior is explicitly conservative, e.g. avoiding macros, some struct/class forms, and non-configured tokens.
- Study notes: the tests reveal the pass is not just string shuffling; it relies on token identity, configured left/right partitions around `"type"`, and many exclusions to avoid semantic breakage.

## `sources/llvm-project/clang/unittests/Format/SortImportsTestJS.cpp`
- Purpose: validates JavaScript/TypeScript import/export sorting, regrouping, symbol sorting, merging, and formatting interactions.
- Important symbols/config: `SortImportsTestJS : testing::Test`; `sort(...)` pipeline calls `sortIncludes(...)`, `applyAllReplacements(...)`, then `reformat(...)`; default style is `getGoogleStyle(LK_JavaScript)`.
- Coverage highlights: basic sorting, default and named bindings, wrapped multi-line imports, comment preservation, grouping by path kind (absolute/parent/relative), exports, side-effect imports, affected-range behavior, trailing commas, case-insensitive ordering, default-import parsing regressions, merge behavior, `clang-format off`, TypeScript `import =` aliases, `import/export type`, and reserved identifier `template`.
- Dependencies: `FormatTestUtils.h`, `clang/Format/Format.h`, `llvm/Support/Debug.h`, `gtest`.
- Integration role: uses the generic include-sorting API for JS sources, showing clang-format treats JS/TS import management as part of the same replacement/reformat pipeline used for C/C++ includes.
- Risks: comments note at least one known merge/comment-loss issue; merging rules intentionally avoid side-effect/default/star cases, so behavior is conservative and fragmented by syntax form.
- Study notes: the most useful mental model is “sort includes” generalized to JS module declarations, with additional symbol-level normalization inside `{...}` and TS-specific syntax awareness.

## `sources/llvm-project/clang/unittests/Format/SortImportsTestJava.cpp`
- Purpose: verifies Java import sorting/grouping rules, including static-import placement, configured group prefixes, range-limited sorting, and formatter-off handling.
- Important symbols/config: `SortImportsTestJava : testing::Test`; `FmtStyle = getGoogleStyle(LK_Java)`; `FmtStyle.JavaImportGroups = {"com.test", "org", "com"}`; `FmtStyle.SortIncludes.IgnoreCase = true`; `FmtStyle.SortJavaStaticImport = SJSIO_{Before,After}`.
- Coverage highlights: static-vs-normal splitting, case ordering, insertion into existing split groups, fallback placement of unspecified groups, no sorting outside range, comment attachment around affected imports, deduplication, package-statement handling, class-declaration stop condition, and non-import false positives like `importFile()`.
- Dependencies: `clang/Format/Format.h`, `gtest`, tooling ranges and replacement utilities through the format API.
- Integration role: language-specific front-end test for the shared import-sorting engine, ensuring Java semantics differ correctly from JS/C++.
- Risks: behavior is strongly style-driven; grouping depends on configured prefix order, and tests show sorting stops at structural boundaries like class declarations, so embedded strings/comments with `import` text are intentionally ignored.
- Study notes: unlike JS, Java import sorting is mostly line-level and group-level; the constructor setup is the key entry point for understanding expected behavior.

## `sources/llvm-project/clang/unittests/Format/SortIncludesTest.cpp`
- Purpose: large regression suite for C/C++/ObjC include sorting, deduplication, regrouping, main-header detection, cursor remapping, BOM/CRLF handling, raw-string immunity, and configuration switches.
- Important symbols/config: `SortIncludesTest : test::FormatTestBase`; `FmtStyle` and `tooling::IncludeStyle &Style`; `Style.IncludeBlocks = IBS_{Preserve,Merge,Regroup}`; `Style.IncludeCategories`; `Style.IncludeIsMainRegex`; `Style.IncludeIsMainSourceRegex`; `Style.MainIncludeChar`; `FmtStyle.SortIncludes.{Enabled,IgnoreCase,IgnoreExtension}`; `newCursor(...)`.
- Coverage highlights: plain sorting, trailing comments/whitespace, explicit sort priorities, main-header-first heuristics, comment-separated blocks, angle-vs-quote grouping, multiline includes, `clang-format off`, `#pragma hdrstop`, UTF-8 BOM, deduplication across and within blocks, affected range recalculation, CRLF cursor mapping, disabling for C#, raw-string literal protection, block-commented includes, and extension-agnostic sorting.
- Dependencies: `FormatTestBase.h`, `clang/Format/Format.h`, LLVM `StringRef`, `Debug`, `gtest`, tooling replacements/ranges.
- Integration role: primary behavioral spec for the core include-sorting subsystem shared across languages; also checks editor-facing cursor stability after replacements.
- Risks: many heuristics depend on filename, regex config, and line ending mode, so regressions can be platform- or project-style-specific. Several `#if 0` tests document known cursor/regrouping gaps.
- Study notes: this file is the best map of supported include-sorting features; the cursor tests are especially important because they expose non-formatting integration requirements for IDE users.

## `sources/llvm-project/clang/unittests/Format/TestLexer.h`
- Purpose: lightweight test utility that turns source snippets into `FormatToken` streams and optionally annotated/unwrapped lines for formatter unit tests.
- Important symbols/config: `TokenList = SmallVector<FormatToken *, 8>`; stream operators for `FormatToken`/`TokenList`; helpers `uneof(...)`, `text(...)`; class `TestLexer`; public methods `lex`, `annotate`, `id`; internal `getNewLexer(...)`.
- Dependencies: private formatter internals `FormatTokenLexer.h`, `TokenAnalyzer.h`, `TokenAnnotator.h`, `UnwrappedLineParser.h`; clang `FileManager`/`SourceManager`; LLVM bump allocator and memory buffers.
- Integration role: shared testing bridge between raw strings and formatter internals. `annotate(...)` runs lexing, unwrapped-line parsing, token annotation, and formatting-information calculation, so higher-level tests can inspect token properties without full formatting passes.
- Risks: utility returns token pointers backed by externally owned allocator/buffer state, so lifetime is tied to test fixture storage; `id(...)` asserts single-token expansion and is only safe for tightly controlled inputs.
- Study notes: this header explains how many formatter tests bypass the full user API and directly exercise lexical/annotation stages; `SourceManagerForFile("test.cpp", "")` and per-call buffer creation keep tests isolated while still using real clang source machinery.
