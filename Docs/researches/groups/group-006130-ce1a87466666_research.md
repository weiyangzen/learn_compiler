## `sources/llvm-project/clang/unittests/Tooling/RefactoringTest.cpp`
- Purpose: broad regression suite for `clang::tooling` refactoring primitives: `Replacement`, `Replacements`, `Range`, `AtomicChange`, file grouping, formatting/application helpers, and merged-edit behavior.
- Important symbols/configuration: `checkReplacementError()` validates structured `ReplacementError` payloads; `TestVisitor` plus small AST visitors exercise `Replacement` construction from AST nodes and spelling locations; `FlushRewrittenFilesTest`, `AtomicChangeTest`, `ApplyAtomicChangesTest`, and `MergeReplacementsTest` cover disk flush, YAML round-trip, formatting/cleanup policy, include insertion/removal, and merge semantics. `ApplyChangesSpec` toggles `Cleanup`, `Format`, and style (`format::getLLVMStyle()` or explicit YAML style text).
- Dependencies: `clang/Tooling/Refactoring.h`, `clang/Tooling/Refactoring/AtomicChange.h`, `clang/Format/Format.h`, `clang/Rewrite/Core/Rewriter.h`, `clang/Tooling/Tooling.h`, AST/Frontend classes, LLVM VFS/filesystem, and `ReplacementTest`/`RewriterTestContext` fixtures.
- Integration role: this file defines the behavior contract for tooling edits: overlap detection, duplicate insertion handling, path normalization/grouping, cursor shift computation, cross-file formatting, and cleanup of syntactic artifacts after removal. Downstream refactoring utilities rely on these semantics staying stable.
- Risks: tests are dense and behavior-driven, so subtle ordering rules are easy to break without obvious API changes; some assertions are whitespace-sensitive YAML/string goldens; there is duplicated temp-file logic here and in `RewriterTestContext.h`; AST-node replacement tests assume exact source offsets/spelling behavior around macros.
- Study notes: read in clusters rather than linearly: `Replacement` application/addition rules, `Range` transformation math, `AtomicChange` serialization/edit aggregation, then `applyAtomicChanges()` formatting/cleanup cases. The merge tests are especially useful for understanding how sequential edits are collapsed into a single replacement set.

## `sources/llvm-project/clang/unittests/Tooling/ReplacementTest.h`
- Purpose: lightweight shared test utilities for replacement-focused unit tests.
- Important symbols/configuration: `toReplacements()` builds a `tooling::Replacements` from a `std::set<Replacement>` and fails the test on `add()` errors; `ReplacementTest` fixture exposes `createReplacement()` and a ready `RewriterTestContext`.
- Dependencies: `RewriterTestContext.h`, `clang/Tooling/Core/Replacement.h`, and gtest.
- Integration role: centralizes fixture setup and replacement construction so tests in `RefactoringTest.cpp` can use stable helpers instead of rebuilding `SourceManager`/`Rewriter` state.
- Risks: helper returns an empty `Replacements` after the first add failure, which can hide later issues if reused incautiously; use of `EXPECT_TRUE(!Err)` means the test continues after failure until the explicit early return.
- Study notes: this file is thin but important because it shows the canonical test-time construction path for `Replacement` objects from `SourceLocation`.

## `sources/llvm-project/clang/unittests/Tooling/ReplacementsYamlTest.cpp`
- Purpose: verifies YAML serialization/deserialization for `TranslationUnitReplacements`.
- Important symbols/configuration: exercises `clang/Tooling/ReplacementsYaml.h` via `yaml::Output` and `yaml::Input`; checks scalar formatting for file paths, offsets, lengths, replacement text, and escaped newlines.
- Dependencies: LLVM YAML I/O and `clang::tooling::TranslationUnitReplacements`.
- Integration role: locks the on-disk interchange format used by tooling that exports/imports batches of replacements across translation units.
- Risks: string goldens are whitespace-sensitive; tests cover successful decoding and omitted-context compatibility, but not malformed YAML or duplicate/conflicting entries.
- Study notes: the newline test is the clearest evidence of expected YAML escaping behavior; the “without context” case documents backwards/forgiving read behavior.

## `sources/llvm-project/clang/unittests/Tooling/RewriterTest.cpp`
- Purpose: focused checks for `Rewriter` persistence and a merge edge case using replacements.
- Important symbols/configuration: `RewriterTestContext` fixture; `overwriteChangedFiles()` is expected to return `false` on full success and `true` if some changed files fail to flush while others still proceed; `AdjacentInsertAndDelete` uses `Replacements::merge()` plus `applyAllReplacements()`.
- Dependencies: `RewriterTestContext.h`, `clang/Tooling/Core/Replacement.h`, gtest.
- Integration role: validates disk-write behavior and confirms adjacent delete/insert composition produces the intended final text.
- Risks: return-value polarity of `overwriteChangedFiles()` is easy to misread; tests depend on temp-file creation and filesystem behavior.
- Study notes: pair this with `FlushRewrittenFilesTest` in `RefactoringTest.cpp`; together they define practical expectations for rewrite flushing.

## `sources/llvm-project/clang/unittests/Tooling/RewriterTestContext.h`
- Purpose: reusable test harness that assembles diagnostics, virtual/real filesystems, `FileManager`, `SourceManager`, and `Rewriter`.
- Important symbols/configuration: `RewriterDiagnosticConsumer` counts and prints diagnostics without depending on `clangFrontend`; `RewriterTestContext` overlays an in-memory VFS on top of the real filesystem, supports both `createInMemoryFile()` and `createOnDiskFile()`, exposes `getLocation()`, `getRewrittenText()`, and `getFileContentFromDisk()`.
- Dependencies: Clang basic/source/rewrite components plus LLVM filesystem/path/VFS utilities.
- Integration role: foundational fixture for multiple tooling unit tests, ensuring a uniform edit environment and making source-location-based tests cheap to write.
- Risks: temp files are tracked but not cleaned up here; `createOnDiskFile()` duplicates logic called out by a FIXME; `getFileContentFromDisk()` bypasses cached `FileEntry` state intentionally, which hints at potential stale-descriptor pitfalls in rewrite tests.
- Study notes: this file shows the minimum infrastructure required to unit-test source edits without a full compiler frontend pipeline.

## `sources/llvm-project/clang/unittests/Tooling/SourceCodeBuildersTest.cpp`
- Purpose: tests expression/text-building helpers from `Transformer/SourceCodeBuilders.h`, especially parentheses and access-form synthesis.
- Important symbols/configuration: `wrapSnippet()` synthesizes a small TU with smart-pointer-like types and inheritance; `matchStmt()` builds an AST via `buildASTFromCodeWithArgs`; helpers `testPredicate()`, `testPredicateOnArg()`, `testBuilder()`, and `testBuildAccess()` drive cases for `needParensAfterUnaryOperator`, `mayEverNeedParens`, `isKnownPointerLikeType`, `buildParens`, `buildAddressOf`, `buildDereference`, `buildDot`, `buildArrow`, and `buildAccess`. `PLTClass` changes pointer-like interpretation.
- Dependencies: AST matchers, `Tooling.h`, `Transformer/SourceCodeBuilders.h`, LLVM support matchers, gmock/gtest.
- Integration role: codifies how transformer utilities print valid source snippets when adapting expressions between value, pointer, and smart-pointer forms.
- Risks: these helpers are syntax-sensitive and rely on AST normalization choices such as ignored implicit nodes and elidable constructors; custom “Smart” type demonstrates that only known pointer-like classes receive special treatment.
- Study notes: this is the best map for the text-generation rules used by higher-level transformer stencils; follow the tests by operation family rather than in declaration order.

## `sources/llvm-project/clang/unittests/Tooling/SourceCodeTest.cpp`
- Purpose: validates source-extraction and editable-range utilities in `Transformer/SourceCode.h`, especially around macro expansions, comments, and declaration-associated ranges.
- Important symbols/configuration: custom visitors (`IntLitVisitor`, `CallsVisitor`, `TypeLocVisitor`), annotation-based matchers (`EqualsRange`, `EqualsAnnotatedRange`, `AnnotatedCodeVisitor`), and direct tests for `getText`, `getExtendedText`, `getExtendedRange`, `maybeExtendRange`, `getAssociatedRange`, `getFileRangeForEdit`, `validateEditRange`, and dependent `CallExpr::getCallReturnType()`.
- Dependencies: `TestVisitor.h`, AST matchers, lexer, diagnostics/source-location APIs, LLVM annotations and error-testing helpers.
- Integration role: defines which AST ranges can be safely mapped back to file text for edits, a core requirement for refactoring/transformer correctness in the presence of macros and templates.
- Risks: macro-edit policy is subtle: whole macro args may be editable, partial or expansion-derived ranges often are not; many tests hinge on exact token/char-range interpretation and comment-association heuristics, so lexer/source-manager behavior changes can cause wide fallout.
- Study notes: separate the file mentally into three domains: text retrieval, declaration-associated range discovery, and edit-range validation. The parameterized `GetFileRangeForEditTest` cases are the clearest specification of expansion handling.

## `sources/llvm-project/clang/unittests/Tooling/StandardLibraryTest.cpp`
- Purpose: tests the standard-library inclusion/symbol database and recognizer in `clang::tooling::stdlib`.
- Important symbols/configuration: `lookup()` resolves `NamedDecl`s from `TestAST`; tests cover `stdlib::Header::named/all`, `stdlib::Symbol::named/all/header/headers`, `stdlib::Recognizer`, language-specific behavior (`Lang::C` vs `Lang::CXX`), experimental namespaces, C compatibility mappings, and special C mappings like `size_t`.
- Dependencies: `clang/Tooling/Inclusions/StandardLibrary.h`, `clang/Testing/TestAST.h`, AST declaration/name APIs, LLVM casting/printing, gmock/gtest.
- Integration role: guards the static metadata used for header suggestion/inclusion analysis and verifies recognizer logic against inline namespaces, nested standard-library entities, and C/C++ namespace differences.
- Risks: recognizer behavior depends on curated stdlib metadata and namespace heuristics; incomplete mappings would surface as false negatives, while overbroad matching could misclassify user symbols.
- Study notes: the `Recognizer` tests are the most informative part because they show how real AST declarations are mapped back to canonical stdlib symbols despite inline namespaces and nesting.

## `sources/llvm-project/clang/unittests/Tooling/StencilTest.cpp`
- Purpose: exercises transformer `Stencil` combinators for generating rewrite text from matcher bindings.
- Important symbols/configuration: TU builder helpers `wrapSnippet()` and `matchStmt()`; `StencilTest::testError()` and `testUnboundNodeError()` verify failure paths; combinators under test include `cat`, `node`, `statement`, `ifBound`, `selectBound`, `expression`, `deref`, `addressOf`, `maybeDeref`, `maybeAddressOf`, `access`, `describe`, `run`, and `dPrint`. The final block checks `toString()` renderings for stencil debugging/inspection.
- Dependencies: `Transformer/Stencil.h`, AST matchers, `Tooling.h`, `FixIt.h`, LLVM error/testing helpers, gmock/gtest.
- Integration role: this is the semantic contract for transformer text templates, including binding lookup, macro-aware node text extraction, smart-pointer-sensitive access synthesis, and human-readable stencil descriptions.
- Risks: evaluation failures are intentionally structured but easy to trigger with unbound nodes or invalid macro ranges; `selectBound` chooses first matching bound ID, so case ordering matters; stringified forms are debug-facing and brittle if combinator printing changes.
- Study notes: read alongside `SourceCodeBuildersTest.cpp` because many stencil operators delegate to the same expression-shaping logic. The macro-range success/failure tests are especially relevant for safe rewrite generation.
