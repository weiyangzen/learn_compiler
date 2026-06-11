## `sources/llvm-project/clang/lib/Format/UnwrappedLineParser.h`
Purpose: declares the formatter phase that turns a token stream into `UnwrappedLine` runs, the structural unit consumed by later formatting passes.

Important symbols/configuration:
- `struct UnwrappedLine` carries tokens, indent/PP levels, macro/pragma flags, declaration hints, continuation state, and opening/closing block line indexes.
- `class UnwrappedLineConsumer` is the callback boundary; `consumeUnwrappedLine()` emits lines and `finishRun()` marks one coherent parse run.
- `class UnwrappedLineParser` exposes `parse()` and a large private parsing surface for C++, ObjC, JS, C#, Verilog, macros, and preprocessor branches.
- Macro and PP state are explicit: `ExpandedLines`, `Unexpanded`, `InExpansion`, `Reconstruct`, `PPStack`, `PPBranchLevel`, include-guard tracking.

Dependencies:
- Relies on `FormatToken`, `FormatStyle`, `AdditionalKeywords`, `SourceManager`, `IdentifierTable`, `MacroExpander`, LLVM containers, and parser-local token typing from `Macros.h`.

Integration role:
- This is the central syntax-to-layout bridge for clang-format. It normalizes many language constructs into isolated unwrapped lines so later formatting can change intra-line layout without cross-line structural damage.

Risks:
- State surface is large and highly coupled: macro reconstruction, multi-run PP parsing, include-guard indentation fixups, and language-specific parsers can interact subtly.
- Comment in header admits known risk around `Line.Level` underflow/mis-accounting.

Study notes:
- Trace `parseLevel`, `parseStructuralElement`, `addUnwrappedLine`, and conditional-compilation helpers first.
- The “multiple coherent runs” model is important for understanding formatting with `#if` and macro expansion.

## `sources/llvm-project/clang/lib/Format/UsingDeclarationsSorter.cpp`
Purpose: implements a `TokenAnalyzer` pass that sorts and deduplicates consecutive `using` declarations.

Important symbols/configuration:
- `compareLabelsLexicographicNumeric()` and `compareLabelsLexicographic()` define two ordering modes keyed by `FormatStyle::SortUsingDeclarationsOptions`.
- `computeUsingDeclarationLabel()` extracts a sortable label only for true using-declarations like `using A::B;`, not aliases like `using A = B;`.
- `endUsingDeclarationBlock()` sorts one contiguous block, deduplicates identical labels, and emits `tooling::Replacement`s or deletions.
- `UsingDeclarationsSorter::analyze()` identifies sortable blocks, respecting PP directives, blank-line boundaries, comments before `using`, and `Finalized` tokens.

Dependencies:
- Uses `AnnotatedLine`, `FormatToken`, `TokenAnalyzer`, `tooling::Replacements`, `SourceManager`, LLVM sort/unique helpers, and formatter style options.

Integration role:
- This is an optional refactoring-style formatter pass layered over tokenized/annotated lines, producing textual replacements rather than directly mutating tokens.

Risks:
- Replacement text is sliced from raw source spans; incorrect token extents or comments mixed into a declaration could produce awkward rewrites.
- Deduplication deletes source ranges entirely, so boundary correctness matters.
- Only affected blocks are rewritten; partial formatting behavior depends on `AffectedRangeMgr`.

Study notes:
- The block-finalization routine is the main logic center.
- Distinguish how sorting keys differ between “lexicographic” and “lexicographic numeric” modes.

## `sources/llvm-project/clang/lib/Format/UsingDeclarationsSorter.h`
Purpose: declares the `UsingDeclarationsSorter` token-analysis pass.

Important symbols/configuration:
- Single class `UsingDeclarationsSorter : public TokenAnalyzer`.
- Constructor takes `Environment` and `FormatStyle`.
- `analyze(...)` returns `{tooling::Replacements, unsigned}` like other formatter analyzers.

Dependencies:
- Depends only on `TokenAnalyzer.h` here; implementation side pulls in formatter/token infrastructure.

Integration role:
- Header provides the pluggable analyzer surface used by clang-format’s formatting pipeline.

Risks:
- Minimal here; behavior lives entirely in the `.cpp`.

Study notes:
- Read alongside `TokenAnalyzer` to understand lifecycle and why this pass emits replacements instead of modifying layout state in place.

## `sources/llvm-project/clang/lib/Format/WhitespaceManager.cpp`
Purpose: implements whitespace replacement synthesis and post-layout alignment logic for clang-format.

Important symbols/configuration:
- `WhitespaceManager::Change` is the core unit: original range, target spacing/newlines, alignment anchors, token-length metadata, PP continuation state, and conditional nesting.
- `generateReplacements()` runs the full pipeline: sort changes, compute line-break metadata, apply alignment passes, then materialize `tooling::Replacements`.
- Generic alignment engine is `AlignTokens(...)` plus `AlignTokenSequence(...)`; specialized callers handle macros, assignments, declarations, bitfields, short `case` labels, TableGen constructs, ternaries, trailing comments, escaped newlines, and array initializers.
- `appendIndentText()` encodes tab policy variants (`UT_Never`, `UT_Always`, `UT_ForIndentation`, etc.) when generating final whitespace text.

Dependencies:
- Uses `FormatToken`/`TokenAnnotator` metadata heavily, `SourceManager` for source ordering and slicing, `tooling::Replacements`, and many `FormatStyle` switches.

Integration role:
- This is the final layout materializer for formatted token streams. Upstream formatter phases decide breaks/spacing; this component turns them into stable, source-ordered edits with extra alignment passes.

Risks:
- Alignment is intentionally stateful and heuristic-heavy; recursive scope handling, comment reflow interaction, PP runs, and in-token changes are all subtle.
- Several comments mark known hacky or fragile behavior, especially trailing comment handling and array-initializer splitting.
- Source-order de-duplication in `generateChanges()` must avoid overlapping replacements.

Study notes:
- Start with `generateReplacements()`, then `calculateLineBreakInformation()`, then one alignment family at a time.
- `AlignTokens` is the reusable algorithm to understand before studying specialized alignment options.

## `sources/llvm-project/clang/lib/Format/WhitespaceManager.h`
Purpose: declares the whitespace/replacement manager used after token formatting decisions are made.

Important symbols/configuration:
- Public API: `replaceWhitespace`, `addUntouchableToken`, `replaceWhitespaceInToken`, `addReplacement`, `generateReplacements`, and CRLF detection.
- `struct Change` stores per-token or in-token whitespace edits plus derived alignment metadata such as `TokenLength`, `PreviousEndOfTokenColumn`, and `ConditionalsLevel`.
- Private helpers cover all major alignment families and array-initializer cell analysis (`CellDescription`, `CellDescriptions`).

Dependencies:
- Depends on `TokenAnnotator.h`, `SourceManager`, and formatter style/token types.

Integration role:
- Defines the contract that every token must be registered exactly once as replaceable or untouchable; that invariant lets later alignment operate globally and safely.

Risks:
- API contract is strict; missing a token or double-registering would corrupt alignment/replacement generation.
- Negative `Spaces` inside comments is explicitly supported, so callers must understand that semantics.

Study notes:
- The `Change` struct is the conceptual model for the `.cpp`.
- The header comments clearly describe invariants and are worth reading before the implementation.

## `sources/llvm-project/clang/lib/Frontend/ASTConsumers.cpp`
Purpose: implements frontend `ASTConsumer` utilities for printing, dumping, listing, and viewing ASTs.

Important symbols/configuration:
- `ASTPrinter` combines `ASTConsumer` with `RecursiveASTVisitor`; modes are `DumpFull`, `Dump`, `Print`, `None`.
- Filter behavior is substring-based on qualified declaration names via `filterMatches()`.
- `DumpLookups` and `DumpDeclTypes` add lookup-table dumping or type dumping beyond normal decl print/dump behavior.
- `ASTDeclNodeLister` prints qualified names of all `NamedDecl`s.
- `ASTViewer` prints top-level function/ObjC method declarations and calls `viewAST()` on bodies.

Dependencies:
- Uses `ASTConsumer`, `ASTContext`, `RecursiveASTVisitor`, `PrettyPrinter`, `raw_ostream`, and AST dump/print facilities.

Integration role:
- These are utility consumers instantiated by frontend factory functions like `CreateASTPrinter`, `CreateASTDumper`, `CreateASTDeclNodeLister`, and `CreateASTViewer`.

Risks:
- Filtering is simple substring matching on qualified names, so output selection is coarse.
- `ASTViewer` is intentionally narrow: only functions and ObjC methods with bodies are visualized.

Study notes:
- `TraverseDecl` override in `ASTPrinter` is the key behavior: match, print once, then stop descending to avoid duplicate output.
- Factory functions show which combinations of flags map to which consumer modes.

## `sources/llvm-project/clang/lib/Frontend/ASTMerge.cpp`
Purpose: implements `ASTMergeAction`, a frontend action adaptor that imports declarations from external AST files before running another action.

Important symbols/configuration:
- `BeginSourceFileAction()` forwards current input/AST unit/compiler instance into the adapted action.
- `ExecuteAction()` loads each AST file with `ASTUnit::LoadFromASTFile`, creates one shared `ASTImporterSharedState`, imports top-level decls with `ASTImporter`, and forwards imported decls to the active `ASTConsumer`.
- Skips re-importing `__va_list_tag` and `__builtin_va_list`.
- Capability queries (`usesPreprocessorOnly`, `hasPCHSupport`, etc.) delegate to `AdaptedAction`.

Dependencies:
- Depends on `ASTUnit`, `ASTImporter`, diagnostics, `CompilerInstance`, and `FrontendAction` infrastructure.

Integration role:
- Acts as a wrapper around an existing frontend action so merged AST contents appear as if they were additional top-level declarations for the current compilation.

Risks:
- Import failures are silently consumed with `llvm::consumeError`, so merge loss is non-fatal but potentially opaque.
- Imported declarations are immediately handed to the consumer; ordering and semantic interaction depend on importer correctness.

Study notes:
- The shared importer state across AST files is important; it preserves cross-import consistency.
- `ExecuteAction()` is the only nontrivial method; the rest is adapter plumbing.

## `sources/llvm-project/clang/lib/Frontend/ASTUnit.cpp`
Purpose: core implementation of `ASTUnit`, clang’s reusable translation-unit container for parsing, loading serialized ASTs, preambles, reparsing, diagnostics capture, serialization, and code completion caching.

Important symbols/configuration:
- Utility helpers: `SimpleTimer`, `valueOrNull`, `moveOnNoError`, main-file remapping loader, and hashing helpers for macros/top-level decls.
- Diagnostics infrastructure: `FilterAndStoreDiagnosticConsumer`, `CaptureDroppedDiagnostics`, source-file filtering, and standalone diagnostic translation.
- AST loading path: `LoadFromASTFile()` reconstructs language/PP/header/target state from a serialized AST, builds `Preprocessor`, `ASTContext`, `ASTReader`, and optionally `Sema`.
- Parse/reparse path: `Parse()`, `LoadFromCompilerInvocation()`, `Reparse()`, `ResetForParse()`, and preamble support via `getMainBufferWithPrecompiledPreamble()`.
- Top-level tracking: `TopLevelDeclTrackerConsumer`, `TopLevelDeclTrackerAction`, `ASTUnitPreambleCallbacks`, file-level declaration indexing, and hash maintenance.
- Code completion: `CacheCodeCompletionResults()`, `AugmentedCodeCompleteConsumer`, hidden-name filtering, and reuse of cached global completions.
- Serialization and location helpers: `Save()`, `serialize()`, preamble/main-file location mapping, preprocessing entity access, input kind inference, debug-only concurrency guard.

Dependencies:
- Very broad frontend/AST/sema/serialization stack: `CompilerInvocation`, `CompilerInstance`, `Preprocessor`, `ASTReader/Writer`, `PrecompiledPreamble`, `Sema`, `HeaderSearch`, VFS/FileManager/SourceManager, diagnostics, and LLVM support utilities.

Integration role:
- `ASTUnit` is a high-level orchestration object used by libclang/editor-style workflows where TUs must be loaded, reparsed, queried, code-completed, or serialized incrementally.

Risks:
- This file coordinates many lifetimes manually: remapped buffers, diagnostic clients, preamble state, compiler-instance transfer, and crash-recovery cleanup.
- Multiple paths intentionally swallow errors with `consumeError`, reducing visibility into failures.
- Preamble reuse and location remapping are correctness-sensitive and depend on source-manager identity preservation.
- Hash-based code-completion cache invalidation is approximate by design.

Study notes:
- Read by subsystem: loading, parsing/reparsing, preamble, top-level tracking, code completion, serialization.
- `transferASTDataFromCompilerInstance()` is central to understanding ownership movement from `CompilerInstance` into `ASTUnit`.

## `sources/llvm-project/clang/lib/Frontend/CMakeLists.txt`
Purpose: build definition for the `clangFrontend` library.

Important symbols/configuration:
- `add_subdirectory(Rewrite)` includes the rewrite-related frontend subcomponent.
- `LLVM_LINK_COMPONENTS` lists required LLVM pieces: `BitReader`, `BitstreamReader`, `Option`, `Plugins`, `ProfileData`, `Support`, `TargetParser`.
- `add_clang_library(clangFrontend ...)` enumerates frontend source files included in the library, including `ASTConsumers.cpp`, `ASTMerge.cpp`, `ASTUnit.cpp`, diagnostics, preamble, and serialization-adjacent utilities.
- `DEPENDS` includes generated/option targets like `ClangDriverOptions` and `intrinsics_gen`.
- `LINK_LIBS` ties against `clangAPINotes`, `clangAST`, `clangBasic`, `clangOptions`, `clangEdit`, `clangLex`, `clangParse`, `clangSema`, `clangSerialization`.

Dependencies:
- This file is the declarative integration point for CMake/LLVM build graph and library link topology.

Integration role:
- Determines what compiles into `clangFrontend` and which lower-level Clang/LLVM libraries it consumes.

Risks:
- Build drift risk: adding new frontend implementation files without updating this list would exclude them from the library.
- Link dependency errors surface here when source uses new subsystems.

Study notes:
- Useful for scoping the frontend library boundary and identifying adjacent implementation files not included in the current work item.

## `sources/llvm-project/clang/lib/Frontend/ChainedDiagnosticConsumer.cpp`
Purpose: provides the out-of-line anchor definition for `ChainedDiagnosticConsumer`.

Important symbols/configuration:
- Only `void ChainedDiagnosticConsumer::anchor() { }`.

Dependencies:
- Depends on the corresponding header/class declaration.

Integration role:
- Typical LLVM pattern to emit a vtable/key function in one TU for an abstract or polymorphic class.

Risks:
- No algorithmic logic here.

Study notes:
- Only relevant as binary/linkage scaffolding.

## `sources/llvm-project/clang/lib/Frontend/ChainedIncludesSource.cpp`
Purpose: builds in-memory chained PCHs from a list of include files, mainly for testing.

Important symbols/configuration:
- `class ChainedIncludesSource : public ExternalSemaSource` owns the per-include `CompilerInstance`s and forwards memory-usage accounting to nested external AST sources.
- `createASTReader()` loads an in-memory PCH/PCM buffer set into an `ASTReader`, registers built modules in the in-memory module cache, and applies suggested predefines to the preprocessor.
- `createChainedIncludesSource()` iterates `PreprocessorOpts.ChainedIncludes`, clones the invocation per header, strips regular include/macro options, parses each include as `TU_Prefix`, serializes it through `PCHGenerator`, and chains subsequent readers against earlier serialized buffers.
- Final result is a `MultiplexExternalSemaSource` combining the chained source and the final `ASTReader`.

Dependencies:
- Uses `CompilerInstance`, `CompilerInvocation`, `ASTUnit`, `Preprocessor`, `PCHGenerator`, `ASTReader`, `ParseAST`, `InMemoryModuleCache`, `MultiplexExternalSemaSource`, and text diagnostics.

Integration role:
- Supplies an external semantic source backed by chained in-memory PCHs, useful for tests or specialized prefix-header workflows rather than normal production compilation.

Risks:
- Heavy cloning/manual setup of compiler instances makes option drift possible if new relevant invocation fields are added elsewhere.
- Reader creation failure returns `nullptr` without richer recovery.
- Serial buffers are copied repeatedly; comments note a TODO to avoid reallocation.

Study notes:
- The per-include loop is the key algorithm: parse include `i`, serialize to memory, then use it as implicit PCH input for include `i+1`.
- Watch the distinction between the temporary chained compiler instances and the final `OutReader` attached to the caller’s `CompilerInstance`.
