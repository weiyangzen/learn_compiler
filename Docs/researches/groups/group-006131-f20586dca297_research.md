## `sources/llvm-project/clang/unittests/Tooling/Syntax/BuildTreeTest.cpp`
- Purpose: exhaustive parameterized tests for `clang::syntax::buildSyntaxTree`, asserting the dumped concrete syntax tree shape for declarations, statements, expressions, templates, macros, literals, and declarator edge cases.
- Important symbols: `BuildSyntaxTreeTest : SyntaxTreeTest`, `treeDumpEqual()`, `treeDumpEqualOnAnnotations()`, and `errorOK()`. `treeDumpEqualOnAnnotations()` uses `llvm::Annotations` plus `nodeByRange()` to validate subtrees for annotated source spans.
- Dependencies: relies on `TreeTestBase.h` for compiler setup, token manager/ar​​ena ownership, `buildTree()`, and subtree lookup; uses GoogleTest parameterization over `allTestClangConfigs()`.
- Integration role: this is the main behavioral spec for the syntax-tree builder across language modes and targets, including Windows delayed-template-parsing behavior gates like `hasDelayedTemplateParsing()`.
- Risks/limitations visible here: many tests explicitly document unsupported or lossy modeling via `UnknownExpression`, `UnknownStatement`, `UnknownDeclaration`, and `FIXME` notes; tree shape is string-dump based, so refactors in dump formatting or node-role naming can cause broad churn.
- Study notes: the file is effectively a feature matrix for syntax-tree coverage. The fastest way to learn supported syntax nodes is to scan the `TEST_P` names and note where version guards (`isCXX11OrLater()`, `isC99OrLater()`, etc.) and macro mutability markers (`unmodifiable`) appear.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/CMakeLists.txt`
- Purpose: defines the `SyntaxTests` unittest target.
- Important configuration: `add_clang_unittest(SyntaxTests ...)` includes `TreeTestBase.cpp`, `BuildTreeTest.cpp`, `MutationsTest.cpp`, `SynthesisTest.cpp`, `TreeTest.cpp`, and `TokensTest.cpp`.
- Dependencies: links against `clangAST`, `clangBasic`, `clangFrontend`, `clangLex`, `clangSerialization`, `clangTooling`, `clangToolingCore`, `clangToolingSyntax`, plus test libs `clangTesting`, `LLVMTestingAnnotations`, and `LLVMTestingSupport`; requires LLVM `Support`.
- Integration role: this target groups syntax-tree, token-buffer, synthesis, and mutation tests into one unit-test binary.
- Risks/study notes: link dependencies show the test surface crosses parsing, lexing, serialization, tooling, and syntax subsystems; adding new test helpers here can silently broaden binary linkage and test startup cost.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/MutationsTest.cpp`
- Purpose: tests syntax-tree mutation APIs by editing an existing tree and materializing source edits through replacements.
- Important symbols: `MutationTest : SyntaxTreeTest`, `Transformation` callback type, `CheckTransformation()`, and the reusable `RemoveStatement` lambda.
- Dependencies: includes `clang/Tooling/Syntax/Mutations.h`, `BuildTree.h`, `TreeTestBase.h`; uses `syntax::computeReplacements()` and `tooling::applyAllReplacements()`.
- Integration role: validates the end-to-end pipeline “build tree -> mutate nodes -> compute replacements -> rewrite source,” not just in-memory structural changes.
- Risks/limitations visible here: coverage is intentionally narrow, only statement removal inside compound/conditional contexts; behavior depends on `canModify()`, `isDetached()`, and `isOriginal()` semantics, so macro-backed or otherwise unmodifiable nodes are not exercised.
- Study notes: this file is the clearest example of how mutation APIs are expected to be consumed in tooling code.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/SynthesisTest.cpp`
- Purpose: tests synthesized syntax-node creation and deep-copy utilities independent of parsing real source.
- Important symbols: `SynthesisTest`, `treeDumpEqual(Node*, Dump)`, `createLeaf()`, `createTree()`, `deepCopyExpandingMacros()`, and `createEmptyStatement()`.
- Dependencies: uses `BuildTree.h` and `Nodes.h`, plus `TreeTestBase` to initialize `Arena` and token manager before creating detached synthesized nodes.
- Integration role: verifies builder helpers for constructing new syntax trees and for cloning original trees into modifiable synthesized form, including macro-expanded copies.
- Risks/limitations visible here: tests mostly assert dump shape and synthesized flags rather than semantic correctness after insertion into larger trees; `DeepCopy_Synthesized` explicitly notes missing independence/mutation checks.
- Study notes: useful for understanding the object model split between original tokens/nodes and detached synthesized copies.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/TokensTest.cpp`
- Purpose: comprehensive tests for `syntax::TokenCollector`, `TokenBuffer`, raw tokenization, macro-expansion mapping, file/range mapping, and helper queries over spelled vs expanded tokens.
- Important symbols: matcher helpers (`SameRange`, `Kind`, `HasText`, `RangeIs`, `IsExpansion`), `TokenCollectorTest`, `recordTokens()`, `collectAndDump()`, `tokenize()`, `findExpanded()`, `findSpelled()`, and `TokenBufferTest`.
- Dependencies: directly drives frontend setup with `createInvocation`, `CompilerInstance`, `ASTFrontendAction`, `TokenCollector`, in-memory VFS, diagnostics, and extensive GoogleMock matchers.
- Integration role: this is the test spec for token provenance and macro mapping, which the syntax-tree layer depends on for exact source recovery and editable ranges.
- Risks/limitations visible here: many assertions depend on exact dump strings and token ordering; macro mapping semantics are intentionally partial in places (`FIXME` around arguments/digraphs/UCN); some tests permit parse errors (`AllowErrors`) to inspect token streams under invalid code or modules.
- Study notes: the most important conceptual split is `spelledTokens()` vs `expandedTokens()`. The tests around `spelledForExpanded()`, `expandedForSpelled()`, `expansionStartingAt()`, and empty mappings explain the hard cases better than comments elsewhere likely would.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/TreeTest.cpp`
- Purpose: tests core syntax-tree container behavior rather than parsing: leaf discovery, child iteration, generated tree shapes, and `List` element/delimiter interpretation.
- Important symbols: `TreeTest`, helper generators `createTree()`, `generateAllForests()`, `generateAllTreesWithShape()`, plus `ListTest` with `dumpElementsAndDelimiters()` and `dumpNodes()`.
- Dependencies: uses `deepCopyExpandingMacros()` to normalize input nodes, `createLeaf()/createTree()` from syntax APIs, and `role()` matcher from `TreeTestBase.h`.
- Integration role: validates structural APIs used by higher-level tooling that traverses or edits syntax trees without re-parsing source.
- Risks/limitations visible here: tree-shape generation is combinatorial, though test inputs are small; list tests model malformed lists explicitly, so callers must not assume separators imply complete elements.
- Study notes: the `List` tests are a compact guide to how separated lists (`a, b, c`) and terminated lists (`a:: b::`) are represented, including missing element/delimiter recovery.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/TreeTestBase.cpp`
- Purpose: shared test infrastructure for syntax-tree tests, including multi-config frontend setup and subtree lookup by annotated source range.
- Important symbols: internal `tokens(Node*, TokenBufferTokenManager&)`, `allTestClangConfigs()`, `SyntaxTreeTest::buildTree()`, and `SyntaxTreeTest::nodeByRange()`.
- Dependencies: constructs a real `CompilerInstance` with remapped `./input.cpp`, `TokenCollector`, `TokenBuffer`, `TokenBufferTokenManager`, `Arena`, and `buildSyntaxTree`; pulls language/target variants from `clang/Testing/TestLanguage.def`.
- Integration role: centralizes the harness that all syntax tests rely on, including Linux and Windows targets so delayed template parsing is covered in one parameterized suite.
- Risks/limitations visible here: `nodeByRange()` is a recursive exact-range matcher over original tokens only and is marked FIXME for efficiency/public API; `buildTree()` duplicates setup logic also present in `TokensTest`, another FIXME.
- Study notes: this file shows the real execution order of the syntax pipeline: preprocessor token collection first, token manager creation second, syntax-tree construction from `ASTContext` last.

## `sources/llvm-project/clang/unittests/Tooling/Syntax/TreeTestBase.h`
- Purpose: declares the reusable `SyntaxTreeTest` fixture and helpers shared by syntax tests.
- Important symbols: protected `buildTree()`, `nodeByRange()`, stored test state (`Diags`, `FS`, `FileMgr`, `SourceMgr`, `Invocation`, `TB`, `TM`, `Arena`), `allTestClangConfigs()`, and the `role()` matcher.
- Dependencies: pulls in compiler invocation, syntax nodes/tree/token manager/token buffer headers, LLVM annotations, and GoogleTest/GoogleMock.
- Integration role: gives each syntax-related test direct access to the same compiler, source manager, token buffer, and arena state after `buildTree()`.
- Risks/study notes: fixture state is mutable and only valid after `buildTree()`; tests implicitly depend on this lifecycle, so misuse would be easy if new tests access `TM`/`Arena` too early.

## `sources/llvm-project/clang/unittests/Tooling/TestVisitor.h`
- Purpose: reusable utility layer for RecursiveASTVisitor-style tooling tests outside the syntax-tree subsystem.
- Important symbols: `detail::TestVisitorHelper`, its `Language` enum and `runOver()`, nested `FindConsumer` and `TestAction`, `detail::ExpectedLocationVisitorHelper`, public `TestVisitor`, and `ExpectedLocationVisitor`.
- Dependencies: uses `DynamicRecursiveASTVisitor`, `tooling::runToolOnCodeWithArgs()`, frontend action/consumer plumbing, and GoogleTest expectations.
- Integration role: provides a small harness for tests that want to run visitor logic over in-memory code snippets and optionally assert expected/disallowed source locations.
- Risks/limitations visible here: language coverage is hard-coded and slightly dated (`Lang_CXX2a` naming); `ExpectedLocationVisitorHelper` performs checks in its destructor, so failures are deferred and stateful; comments note CRTP alternatives for more advanced traversal modes.
- Study notes: this header is infrastructure, not a test itself. It is useful when reading other unit tests that inherit `TestVisitor` or `ExpectedLocationVisitor`.

## `sources/llvm-project/clang/unittests/Tooling/ToolingTest.cpp`
- Purpose: broad regression suite for generic Clang tooling APIs: `runToolOnCode`, `buildASTFromCode`, `ToolInvocation`, `ClangTool`, argument adjusters, diagnostics plumbing, compilation-database handling, progress reporting, and special driver modes.
- Important symbols: helper actions/consumers like `TestAction`, `FindTopLevelDeclConsumer`, `FindClassDeclXConsumer`, `SkipBodyAction`, `CheckColoredDiagnosticsAction`, `VerifyEndCallback`, `CommandLineExtractorTest`, and `runToolWithProgress()`.
- Dependencies: spans AST, frontend, driver, `ASTUnit`, compilation databases, virtual filesystems, diagnostics, target initialization, and JSON handling.
- Integration role: this is a high-level contract test for the public tooling layer that syntax tests indirectly build upon for in-memory compilation and action execution.
- Risks/limitations visible here: test coverage is wide but shallow per feature; several tests are platform-gated or driver-mode-sensitive, and many assert behavior via success/failure only rather than deep semantic inspection.
- Study notes: if the goal is understanding Clang Tooling entry points, focus on the clusters around `runToolOnCode*`, `ToolInvocation`, `ClangTool` argument adjusters, and `buildASTFromCodeWithArgs`; they define the main supported ways tests and tools bootstrap compilation.
