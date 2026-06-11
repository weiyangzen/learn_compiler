## `sources/llvm-project/clang/unittests/Format/TokenAnnotatorTest.cpp`
Purpose: exhaustive unit coverage for `clang::format` token annotation, validating how `TestLexer::annotate()` classifies `FormatToken` kinds/types, brace kinds, precedence, and split penalties across many languages and grammar edge cases.

Important symbols/configuration:
- `TokenAnnotatorTest::annotate(StringRef, const FormatStyle&)` is the test entrypoint; default style is `getLLVMStyle()`.
- Local `operator==(const FormatToken&, const FormatToken&)` only compares lexer kind and token type, used in requires-clause regression checks.
- Assertion macros like `EXPECT_TOKEN_KIND`, `EXPECT_TOKEN_TYPE`, `EXPECT_BRACE_KIND`, `EXPECT_SPLIT_PENALTY` keep tests focused on annotator output.
- Tests mutate `FormatStyle` knobs such as `TypeNames`, `AttributeMacros`, `WhitespaceSensitiveMacros`, `StatementAttributeLikeMacros`, `TemplateNames`, `VariableTemplates`, `TypenameMacros`, `AllowBreakBeforeQtProperty`, and language kind selectors like `LK_C`, `LK_ObjC`, `LK_Verilog`, `LK_TableGen`, `LK_JavaScript`, `LK_Java`, `LK_CSharp`, `LK_Json`.

Dependencies:
- `clang/Format/Format.h` for `FormatStyle`, `FormatToken`, token-type enums, brace kinds, precedence.
- `FormatTestUtils.h` and `TestLexer.h` provide the lightweight lexer/annotator harness.
- `gtest` is the assertion framework.
- Implicit dependency on large parts of clang-format parsing heuristics: overloaded operators, templates, requires clauses, lambdas, attributes, ObjC, Verilog, TableGen, Java, C#, JSON.

Integration role:
- This file is a behavioral specification for `TokenAnnotator`; changes in annotation heuristics will usually need matching edits here.
- It guards formatting correctness rather than AST correctness: the focus is token classification that later drives spacing, line breaking, indentation, and penalty computation.
- The breadth of language coverage shows `TokenAnnotator` is shared infrastructure across many frontends supported by clang-format.

Risks:
- Heavy use of positional assertions like `Tokens[17]` makes the suite brittle to lexer/token stream shape changes, even when semantics remain valid.
- Many comments note current nonideal behavior (`FIXME`, “Not TT_...”), so some tests intentionally lock in quirks.
- Cross-language coverage in one file makes regressions easy to detect but harder to localize.
- Style-driven tests can fail if defaults or macro-handling policy changes elsewhere.

Study notes:
- Best read by feature cluster: operators/pointers, declarations, templates/requires, language-specific sections.
- The `RequiresDoesNotChangeParsingOfTheRest` test is especially valuable: it checks structural token-stream preservation after injecting requires clauses.
- Verilog and TableGen sections show how far token annotation extends beyond C++ and what custom token types exist for non-C-family grammars.
- Use this file as a map of supported `TT_*` categories and when style configuration can override ambiguous parsing.

## `sources/llvm-project/clang/unittests/Format/UsingDeclarationsSorterTest.cpp`
Purpose: unit tests for `format::sortUsingDeclarations`, covering ordering, block segmentation, deduplication, comment preservation, range-limited sorting, and style-dependent comparator behavior.

Important symbols/configuration:
- `UsingDeclarationsSorterTest::sortUsingDeclarations(...)` wraps `format::sortUsingDeclarations`, applies returned `tooling::Replacements`, and asserts replacement application succeeds.
- `DEBUG_TYPE` plus `LLVM_DEBUG` emit before/after buffers for opt-in debugging.
- Tests explicitly switch `FormatStyle::SortUsingDeclarations` between `SUD_LexicographicNumeric` and `SUD_Lexicographic`.

Dependencies:
- `clang/Format/Format.h` for sorter API and style enum.
- `tooling::Range`, `tooling::Replacements`, and `applyAllReplacements` from clang tooling infrastructure.
- `llvm/Support/Debug.h` and `gtest`.

Integration role:
- This suite defines the expected public behavior of using-declaration sorting as a source-to-source transformation.
- It verifies that sorting respects formatting boundaries: empty lines, `using namespace`, PP directives, `clang-format off/on`, comments, aliases, and scopes.
- Range-based tests confirm integration with partial-formatting workflows used by editors and incremental tools.

Risks:
- Assertions are output-string exact, so unrelated whitespace/comment movement changes can break tests.
- Comparator behavior differs subtly between lexicographic modes, especially for namespace-depth ordering and case handling; those policy choices are encoded here.
- Deduplication behavior is tested only for plain using declarations, not aliases or more complex syntax.

Study notes:
- The helper overload that defaults to full-file range mirrors normal formatter usage.
- The tests imply sorting operates on contiguous blocks and preserves block boundaries aggressively.
- Operator using-declarations are intentionally left unsorted semantically (`operator()`, `operator-`, `operator+` case), showing the sorter avoids over-normalizing tricky declarations.
- The namespace-depth cases are useful for understanding the comparator’s “name before namespace subtree” policy.

## `sources/llvm-project/clang/unittests/Frontend/ASTUnitTest.cpp`
Purpose: tests persistence, file-buffer behavior, module-header handling, and command-line ASTUnit creation error/working-directory behavior in the frontend layer.

Important symbols/configuration:
- `ASTUnitTest::createASTUnit(bool isVolatile)` builds a temporary empty C++ source file, creates diagnostics and invocation objects, then calls `ASTUnit::LoadFromCompilerInvocation(...)`.
- Shared fixture state: temporary file descriptor/path, `ToolOutputFile`, `DiagnosticOptions`, `DiagnosticsEngine`, `CompilerInvocation`, `PCHContainerOperations`.
- Tests cover:
  - save/load preservation of printing-policy language options,
  - `getBufferForFile()` behavior when AST is volatile,
  - textual module headers in an in-memory VFS,
  - `CreateASTUnitFromCommandLine()` early-error path,
  - `-working-directory` propagation into both `FileSystemOptions` and VFS cwd.

Dependencies:
- Frontend/driver APIs: `CreateASTUnitFromArgs.h`, `CreateInvocationFromArgs.h`, `ASTUnit.h`, `CompilerInstance.h`, `CompilerInvocation.h`.
- Filesystem/VFS support: `FileManager`, `ToolOutputFile`, `VirtualFileSystem`, `FileSystem`, `Path`.
- `HeaderSearch` for textual-header probe.
- `gtest`.

Integration role:
- Exercises ASTUnit as a persisted and reloadable compilation artifact, not just an in-memory parse result.
- Connects driver-style argument parsing with frontend AST loading, which matters for tools like indexing, refactoring, and IDE services.
- Uses both real FS and in-memory FS paths, covering two common integration modes.

Risks:
- Temporary-file lifecycle is stateful in the fixture; failures before cleanup/commit can leave temp files behind.
- `createASTUnit()` writes an empty source and uses minimal args, so coverage is narrow for language-mode interactions.
- The `ModuleTextualHeader` test mainly guards against crashes, not semantic correctness beyond `getExistingFileInfo`.

Study notes:
- `SaveLoadPreservesLangOptionsInPrintingPolicy` is the strongest regression test here: it checks that serialized ASTUnit reload reconstructs language-sensitive printing policy correctly.
- The `isVolatile` flag materially changes file-buffer access expectations; that is the point of `GetBufferForFileMemoryMapping`.
- `LoadFromCommandLineEarlyError` demonstrates the `ErrUnit` out-parameter contract for partial failure reporting.

## `sources/llvm-project/clang/unittests/Frontend/CMakeLists.txt`
Purpose: declares the `FrontendTests` unittest target and its source/library/component dependencies.

Important symbols/configuration:
- `add_clang_unittest(FrontendTests ...)` lists all source files compiled into the frontend unittest binary.
- `CLANG_LIBS` links against `clangAST`, `clangBasic`, `clangFrontend`, `clangLex`, `clangSema`, `clangCodeGen`, `clangFrontendTool`, `clangSerialization`, `clangTooling`.
- `LLVM_COMPONENTS` adds `Support` and `TargetParser`.

Dependencies:
- CMake-side integration with LLVM/Clang test build macros.
- Source membership includes the frontend tests in this work item plus other adjacent test files not shown.

Integration role:
- This file is the build manifest for the frontend unittest executable.
- Library selection shows which frontend tests depend on serialization, tooling, codegen, and semantic analysis layers.
- It is the place that must be updated when adding/removing frontend unit test translation units.

Risks:
- Missing library dependencies here would surface as link failures rather than test failures.
- The target is fairly broad; overlinking can hide accidental dependency creep between test sources and frontend subsystems.

Study notes:
- The source list is also a quick index of frontend behaviors under unit test: invocation, instance, actions, preambles, diagnostics, search paths, output streams, utilities.
- `clangFrontendTool` and `clangTooling` linkage indicates some tests exercise command-line/tool-style entrypoints, not only raw frontend APIs.

## `sources/llvm-project/clang/unittests/Frontend/CodeGenActionTest.cpp`
Purpose: minimal unit coverage for frontend code generation actions, specifically ensuring a custom no-op codegen action and IR-buffer-based codegen execution succeed.

Important symbols/configuration:
- `NullCodeGenAction : CodeGenAction` constructs with `Backend_EmitMCNull`.
- `ExecuteAction()` intentionally only ensures `Sema` exists if a preprocessor exists; it avoids real backend work.
- `TestNullCodeGen` builds a `CompilerInvocation` with a remapped empty `test.cc`, `Language::CXX`, action `EmitLLVM`, and an i386 Linux triple.
- `CodeGenFromIRMemBuffer` feeds an in-memory LLVM IR buffer as `FrontendInputFile(*MemBuffer, Language::LLVM_IR)` and runs `EmitLLVMOnlyAction`.

Dependencies:
- `clang/CodeGen/CodeGenAction.h`, `BackendUtil.h`, `CompilerInstance.h`, `PreprocessorOptions.h`.
- LLVM support for memory buffers and VFS.
- `gtest`.

Integration role:
- Verifies that `CompilerInstance::ExecuteAction` can run a codegen action with minimal setup and that frontend dispatch handles LLVM IR inputs from memory.
- Serves as a smoke test for frontend/codegen wiring, not IR correctness.

Risks:
- Coverage is intentionally shallow: success is just `EXPECT_TRUE(Success)`.
- `NullCodeGenAction` bypasses most normal `CodeGenAction` behavior, so it detects lifecycle regressions more than backend regressions.
- Hardcoded target triple may hide portability-specific issues if backend defaults change.

Study notes:
- The remapped-file setup in `TestNullCodeGen` is the simplest pattern for unit-testing frontend actions without touching disk.
- `CodeGenFromIRMemBuffer` is useful as a reference for constructing a `FrontendInputFile` directly from `MemoryBuffer`, which is a different path from source-file compilation.

## `sources/llvm-project/clang/unittests/Frontend/CompilerInstanceTest.cpp`
Purpose: validates `CompilerInstance` behavior around VFS overlay adoption, diagnostic consumer ownership, multi-input execution hygiene, and module single-parse callbacks.

Important symbols/configuration:
- `DefaultVFSOverlayFromInvocation` creates a temporary YAML overlay, passes it through `-ivfsoverlay`, then checks `CompilerInstance::createVirtualFileSystem()` and `createFileManager()` honor it.
- `AllowDiagnosticLogWithUnownedDiagnosticConsumer` creates diagnostics with `ShouldOwnClient=false` and `DiagnosticLogFile="-"`, ensuring chained consumers do not crash.
- `MultipleInputsCleansFileIDs` uses an in-memory FS and two inputs (`a.cc`, `a.h`) to verify repeated action execution does not leak/collide file IDs across inputs.
- `SingleModuleParseModeCallback` sets `PreprocessorOptions::SingleModuleParseMode = true`, registers a `PPCallbacks` subclass, and asserts `moduleLoadSkipped()` fires for module `m`.
- `MyAction : SyntaxOnlyAction` adds PP callbacks in `BeginSourceFileAction`, though it then calls `SyntaxOnlyAction::BeginInvocation(CI)` rather than delegating to `BeginSourceFileAction`.

Dependencies:
- Frontend and driver APIs: `CompilerInstance`, `CreateInvocationFromArgs`, `CompilerInvocation`, `FrontendActions`, `TextDiagnosticPrinter`.
- File/VFS support: `FileManager`, `ToolOutputFile`, `InMemoryFileSystem`.
- Diagnostics infrastructure and preprocessor options.
- `gtest`.

Integration role:
- Covers frontend orchestration rather than parsing semantics: how invocation-derived filesystem state, diagnostics chains, multi-input execution, and module callbacks behave in the top-level compiler object.
- The VFS overlay test ensures driver arguments flow all the way into file lookup.
- The multi-input and single-module tests protect subtle state-reset and callback pathways that IDE/tooling workflows depend on.

Risks:
- YAML overlay test depends on correct absolute-path construction and temp-file handling.
- The multi-input FileID regression test relies on carefully aligned synthetic source locations; it is fragile but intentionally so.
- `MyAction::BeginSourceFileAction` calling `SyntaxOnlyAction::BeginInvocation(CI)` is unusual and worth double-checking if behavior changes; the test currently only cares that callbacks are attached and execution succeeds.

Study notes:
- `MultipleInputsCleansFileIDs` is the highest-signal regression case here because it targets a state contamination bug class across sequential inputs.
- The unowned diagnostic consumer test is specifically about consumer chaining side effects, not diagnostic formatting.
- `SingleModuleParseModeCallback` shows the minimal pattern for asserting preprocessor module callbacks using an in-memory module map setup.
