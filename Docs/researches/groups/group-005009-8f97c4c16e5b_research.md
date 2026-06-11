## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/RenamingAction.cpp`
- Purpose: wires rename refactoring rules and AST consumers to find symbol occurrences and emit `AtomicChange`/`Replacement` edits for local and qualified rename flows.
- Important symbols: `findSymbolOccurrences()` resolves USRs from a `NamedDecl`; `RenameOccurrences::initiate()` finds the symbol at a selection and canonicalizes it; `QualifiedRenameRule::initiate()` resolves a fully-qualified name; `createRenameReplacements()` converts `SymbolOccurrences` plus `SymbolName` pieces into per-occurrence `AtomicChange`s.
- Integration: depends on `USRFinder`, `USRFindingAction`, `USRLocFinder`, `SymbolName`, Clang refactoring rule context, and `tooling::createRenameAtomicChanges()` for qualified renames. `RenamingAction::newASTConsumer()` and `QualifiedRenamingAction::newASTConsumer()` are the entry points used by frontend actions.
- Data flow: rule initiation resolves the declaration, occurrence discovery uses AST+USR matching, then replacements are grouped by file via `convertChangesToFileReplacements()`.
- Risks: multiple `FIXME`s show incomplete validation and duplication. New-name validity is not checked; multi-piece names are only partially supported; CLI-style consumers print errors to `errs()` instead of propagating them; local rename emits one `AtomicChange` per occurrence rather than a single transaction.
- Study notes: `RenamingASTConsumer` is the “legacy/local” path driven by old/new spelling and USRs, while `USRSymbolRenamer` uses the richer `createRenameAtomicChanges()` qualified-name machinery.

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/SymbolOccurrences.cpp`
- Purpose: constructs `SymbolOccurrence` storage from symbolic name pieces and source locations.
- Important symbols: `SymbolOccurrence::SymbolOccurrence(const SymbolName&, OccurrenceKind, ArrayRef<SourceLocation>)` computes `SourceRange`s by offsetting each location by the length of each `SymbolName` piece.
- Dependencies: relies on `SymbolName::getNamePieces()` and LLVM `ArrayRef`/`enumerate`; stores either one inline `SingleRange` or heap-allocated `MultipleRanges`.
- Integration: this is a low-level bridge between semantic rename matching and later replacement generation.
- Risks: heavy use of `assert` for size/emptiness invariants; length calculation is byte-count based from `std::string::size()`, so correctness assumes source spelling length matches raw byte offsets.
- Study notes: the inline-single-range fast path suggests occurrence storage is optimized for the common one-piece identifier case.

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFinder.cpp`
- Purpose: finds declarations by cursor location or qualified name, and converts declarations to USRs.
- Important symbols: `NamedDeclOccurrenceFindingVisitor` walks symbol occurrences and tests whether a point lies within every reported `NameRange`; `getNamedDeclAt()` prunes top-level decls before traversal; `NamedDeclFindingVisitor` matches `getQualifiedNameAsString()`; `getUSRForDecl()` wraps `index::generateUSRForDecl`.
- Dependencies: uses `RecursiveSymbolVisitor` for occurrence-aware traversal and `RecursiveASTVisitor` for declaration-name search; depends on `SourceManager` ordering and unified symbol resolution generation.
- Integration: `RenameOccurrences` and `USRFindingAction` use these helpers to resolve the starting declaration for rename.
- Risks: point-in-range logic has a documented missing test for `Point == End`; top-level pruning is heuristic; `getUSRForDecl()` returns empty string on failure/null and callers must treat that carefully.
- Study notes: qualified-name lookup accepts both `A::B` and `::A::B`, which is important for CLI-facing rename commands.

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFindingAction.cpp`
- Purpose: computes the canonical declaration plus the full set of rename-relevant USRs for offsets or qualified names.
- Important symbols: `getCanonicalSymbolDeclaration()` rewrites ctor/dtor selections to the parent class; `AdditionalUSRFinder` expands a seed declaration into related USRs for overridden methods, instantiated methods, ctors/dtors, class/function/variable templates, and specializations; `NamedDeclFindingConsumer` drives lookup from offsets or names and records spelling names plus USR lists.
- Dependencies: uses `RecursiveASTVisitor`, AST template/specialization APIs, and `getUSRForDecl()`/`getNamedDeclAt()`/`getNamedDeclFor()`.
- Integration: this is the discovery phase for `clang-rename` style tooling, preparing `PrevNames` and `USRList` consumed later by renaming actions.
- Risks: behavior is intentionally broad and can rename more than the immediate declaration; error handling is mixed between diagnostics and “force” fallback; several comments indicate unresolved cases such as template instantiation canonicalization and surprising `VarTemplateSpecializationDecl` inputs.
- Study notes: `Find()` first traverses the full AST to cache virtual/instantiated methods, then applies declaration-kind-specific expansion logic; that up-front traversal cost is part of rename correctness for inheritance/template cases.

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRLocFinder.cpp`
- Purpose: finds concrete source locations for USR-based renames and builds replacement-ready rename ranges, including qualification rewriting.
- Important symbols: `USRLocFindingASTVisitor` collects simple `SymbolOccurrences` by scanning symbol occurrences and checking token text against the previous name; `RenameLocFinder` is the richer visitor that records `RenameInfo {Begin, End, FromDecl, Context, Specifier, IgnorePrefixQualifiers}` for declarations, member refs, designated initializers, constructor initializers, `DeclRefExpr`, `TypeLoc`, `UsingDecl`, and nested-name specifiers.
- Dependencies: uses `RecursiveSymbolVisitor`, `RecursiveASTVisitor`, `Lexer`, `ParentMapContext`, `Lookup::replaceNestedName`, `USRFinder`, and many AST type-location classes.
- Integration: `getOccurrencesOfUSRs()` supports simple local rename; `createRenameAtomicChanges()` powers qualified rename and namespace-aware edits.
- Qualification logic: declaration/definition sites can strip prefixes; other references call `replaceNestedName()` or fall back to fully-qualified text when `DeclContext` is the translation unit.
- Risks: many edge cases are called out. Multi-piece names are not supported in `USRLocFindingASTVisitor`; macros are only partly normalized; several paths use `llvm_unreachable` for unsupported `TypeLoc` classes; using-decls need explicit post-pass handling; there are FIXME notes around enum constants, ancestor lookup with multiple parents, and global-scope qualification shortening.
- Study notes: this file contains the hardest rename semantics in the subset. The distinction between “simple token occurrence match” and “semantic rename info with context/specifiers” is central.

## `sources/llvm-project/clang/lib/Tooling/RefactoringCallbacks.cpp`
- Purpose: generic AST-matcher-based refactoring callback framework that accumulates `tooling::Replacement`s per translation unit.
- Important symbols: `RefactoringCallback` owns a `Replacements` set; `ASTMatchRefactorer` registers dynamic matchers and creates `RefactoringASTConsumer`; helper callbacks implement concrete transformations: `ReplaceStmtWithText`, `ReplaceStmtWithStmt`, `ReplaceIfStmtWithItsBody`, `ReplaceNodeWithTemplate`.
- Dependencies: AST Matchers, `Lexer::getSourceText`, `tooling::Replacement`, and `DynTypedMatcher`.
- Integration: match callbacks generate replacements into their own local set, and `RefactoringASTConsumer::HandleTranslationUnit()` flushes them into the shared `FileToReplaces` map.
- Risks: error handling is inconsistent and often fatal or assert-based. Template parsing in `ReplaceNodeWithTemplate::create()` is hand-rolled and only supports literals, `$$`, and `${id}` placeholders. Missing bound nodes trigger `report_fatal_error`.
- Study notes: this is infrastructure rather than a specific refactoring; it provides a reusable “match then rewrite” layer independent of the rename-specific code.

## `sources/llvm-project/clang/lib/Tooling/StandaloneExecution.cpp`
- Purpose: defines a standalone `ToolExecutor` implementation and plugin registration for running one frontend action over positional source files.
- Important symbols: `StandaloneToolExecutor`, `getDefaultArgumentsAdjusters()`, `execute()`, and `StandaloneToolExecutorPlugin`.
- Configuration: default adjusters strip output, force syntax-only mode, and strip dependency-file emission. Constructors explicitly clear `ClangTool`’s built-in adjusters and replace them with this local policy.
- Integration: plugs into `ToolExecutorPluginRegistry` under executor name `"standalone"` and exposes `StandaloneToolExecutor::ExecutorName`.
- Risks: currently supports exactly one action only; empty source path list is an error; failure reporting is string-error based and coarse.
- Study notes: this file is a small execution adapter around `ClangTool`, not a full orchestration layer.

## `sources/llvm-project/clang/lib/Tooling/Syntax/BuildTree.cpp`
- Purpose: builds Clang’s concrete-ish syntax tree from AST nodes plus a token buffer, preserving token coverage, child roles, and modifiability/originality metadata.
- Important symbols: `IgnoreImplicit*` helpers normalize away implicit AST wrappers; `GetStartLoc` and declarator helpers compute syntax ranges; `ASTToSyntaxMapping` maps AST entities to syntax nodes; `syntax::TreeBuilder` manages a forest of pending token-backed subtrees and folds them into larger syntax nodes; `BuildTreeVisitor` is a large post-order `RecursiveASTVisitor` that covers declarations, statements, expressions, type locs, nested-name specifiers, templates, lists, and declarators.
- Dependencies: AST/TypeLoc APIs, `TokenBufferTokenManager`, `syntax::{Nodes,Tokens,Tree}`, `ParentMap`-style lookup through `ASTContext::getParents`, and `NumericLiteralParser` for UDL classification.
- Integration: `syntax::buildSyntaxTree()` constructs `TreeBuilder`, traverses the whole AST, then finalizes a `syntax::TranslationUnit`. This is the core producer for the Syntax library used by later mutation and replacement computation.
- Risks: this code relies heavily on exact token/AST alignment and many assertions. Unsupported constructs fall back to `Unknown*` nodes or `llvm::report_fatal_error`/`llvm_unreachable`; comments note missing coverage and hacks for RAV traversal gaps, decltype/template cases, and nested namespace definitions.
- Study notes: the key design is token-first. Every expanded token starts as a leaf in `Forest`; AST visitation only groups and annotates those leaves. Understanding `foldNode`, `foldList`, role assignment, and the “pending forest” model is more important than memorizing each visitor override.

## `sources/llvm-project/clang/lib/Tooling/Syntax/CMakeLists.txt`
- Purpose: build definition for the `clangToolingSyntax` library.
- Important configuration: sources are `BuildTree.cpp`, `ComputeReplacements.cpp`, `Nodes.cpp`, `Mutations.cpp`, `TokenBufferTokenManager.cpp`, `Synthesis.cpp`, `Tokens.cpp`, and `Tree.cpp`.
- Link dependencies: `clangAST`, `clangBasic`, `clangFrontend`, `clangLex`, `clangToolingCore`; LLVM component dependency is `Support`.
- Build integration: `DEPENDS omp_gen` indicates generated OpenMP artifacts are needed during the build graph.
- Study notes: this target groups tree construction, mutation, token tracking, synthesis, and replacement emission into one library.

## `sources/llvm-project/clang/lib/Tooling/Syntax/ComputeReplacements.cpp`
- Purpose: converts an edited syntax tree back into `tooling::Replacements` by diffing original vs synthesized token spans.
- Important symbols: `enumerateTokenSpans()` walks leaf nodes and coalesces contiguous spans with the same `isOriginal()` state; `rangeOfExpanded()` maps expanded-token ranges back to spelled file ranges; `syntax::computeReplacements()` accumulates inserted text and emits replacements/deletions against gaps in the original stream.
- Dependencies: `TokenBufferTokenManager`, syntax tree node metadata (`isOriginal()`), token-to-text/range mapping, and `tooling::Replacement`.
- Integration: downstream of syntax-tree mutations; relies on the tree builder and synthesis code to correctly mark original vs synthesized leaves.
- Risks: assumes expanded-to-spelled mapping exists for replaced ranges; uses `cantFail` when adding replacements; semantics are token-span based rather than AST-aware, so correctness depends on previous tree/token invariants.
- Study notes: the core algorithm is “stream original/synthesized spans in order, buffering synthesized text until the next original span forces emission.”

## `sources/llvm-project/clang/lib/Tooling/Syntax/Mutations.cpp`
- Purpose: implements a small set of tree mutation primitives, currently focused on statement removal.
- Important symbols: internal `syntax::MutationsImpl::{addAfter, replace, remove}` use private tree links and `replaceChildRangeLowLevel`; public `syntax::removeStatement()` removes a statement directly from a compound block or replaces it with a synthesized empty statement elsewhere.
- Dependencies: `BuildTree.h`, `Nodes.h`, `Tree.h`, and `createEmptyStatement()` from synthesis.
- Integration: mutates syntax trees produced by `buildSyntaxTree()`, with later serialization handled by `computeReplacements()`.
- Risks: guarded almost entirely by assertions; only supports structurally safe removal cases; non-compound contexts degrade to `;`, which preserves parseability but may not preserve formatting or intent.
- Study notes: this file is intentionally minimal. The public API is much smaller than the internal low-level edit capability.

## `sources/llvm-project/clang/lib/Tooling/Syntax/Nodes.cpp`
- Purpose: defines stringification for `NodeKind`/`NodeRole` and typed accessors/helpers for syntax node subclasses.
- Important symbols: `operator<<(NodeKind)`, `operator<<(NodeRole)`, list accessors such as `NestedNameSpecifier::getSpecifiers()`, `CallArguments::getArguments()`, `ParameterDeclarationList::getParameterDeclarations()`, `DeclaratorList::getDeclarators()`, plus many role-based child getters for statement/expression/declaration nodes.
- Dependencies: generated `Nodes.inc` drives `NodeKind` coverage and static assertions; uses `findChild()` and list APIs from `Tree`.
- Integration: this is the ergonomic layer over raw syntax-tree children, used by clients traversing or mutating syntax trees.
- Risks: allocates vectors for accessor results; correctness depends on roles assigned during tree construction; unknown or mismatched roles would surface as failed casts/asserts in debug builds.
- Study notes: the node API is intentionally role-centric. Many getters are thin wrappers around `findChild(NodeRole::...)`, so role assignment in `BuildTree.cpp` defines most high-level behavior.

## `sources/llvm-project/clang/lib/Tooling/Syntax/Synthesis.cpp`
- Purpose: synthesizes modifiable syntax nodes and leaves, including deep-copy operations that expand macros.
- Important symbols: `FactoryImpl` exposes private hooks for marking nodes modifiable, low-level child insertion, and lexing in-memory buffers; `createLeaf()` lexes a spelling into exactly one token; `allocateTree()` is a large `NodeKind` factory; `createTree()` assembles children and roles; `deepCopyExpandingMacros()` clones a subtree using expanded-token text; `createEmptyStatement()` builds a synthesized `;`.
- Dependencies: `TokenBufferTokenManager::lexBuffer`, token spelling tables (`tok::getPunctuatorSpelling`, `getKeywordSpelling`), `BuildTree`/`Tree` internals.
- Integration: supplies synthesized nodes for mutation workflows. `Mutations.cpp` uses `createEmptyStatement()`, and clients can build brand-new syntax trees/leaves using this file.
- Risks: `createLeaf()` lexes from a scratch buffer and explicitly does not support digraphs or line continuations; `allocateTree()` must stay in sync with `NodeKind`; deep-copy expands macros instead of preserving original spelled forms.
- Study notes: this file is the mutation-time complement to `BuildTree.cpp`: one builds original/token-backed trees, the other builds editable/synthesized trees.

## `sources/llvm-project/clang/lib/Tooling/Syntax/TokenBufferTokenManager.cpp`
- Purpose: extends the token manager with the ability to lex ad hoc memory buffers and retain those token arrays.
- Important symbols: `TokenBufferTokenManager::lexBuffer()` creates a fresh `FileID`, tokenizes it, stores the tokens in `ExtraTokens`, and returns `{FileID, ArrayRef<Token>}`.
- Dependencies: `SourceManager`, `tokenize()`, and the token manager’s `ExtraTokens` map.
- Integration: used by syntax synthesis to create synthetic `Leaf` nodes from spellings without touching on-disk files.
- Risks: assumes each created `FileID` is unique in `ExtraTokens`; token array lifetime depends on the owning map entry.
- Study notes: this is a small but critical bridge between synthesized text and the token-based syntax tree representation.

## `sources/llvm-project/clang/lib/Tooling/Syntax/Tokens.cpp`
- Purpose: token collection, token/spelling/expansion mapping, and file-range utilities for the Syntax library.
- Important symbols: `syntax::Token` and `FileRange` helpers; `TokenBuffer` mapping/query methods such as `expandedTokens()`, `spelledForExpanded()`, `expandedForSpelled()`, `expansionStartingAt()`, `expansionsOverlapping()`, `macroExpansions()`; `tokenize()` raw-lexes files/ranges; `TokenCollector` plus nested `CollectPPExpansions` and `Builder` build the full `TokenBuffer`.
- Dependencies: `Preprocessor`, `PPCallbacks`, `Lexer`, `SourceManager`, identifier classification, and Clang token kinds.
- Integration: this is foundational infrastructure for `BuildTree`, `ComputeReplacements`, and synthesis. It records both the expanded token stream and per-file spelled streams, then maps between them across macro expansions.
- Macro handling: `spelledForExpandedSlow()` handles the hard case of macro-argument slices; `Builder` constructs `Mapping`s between spelled and expanded ranges, including empty mappings for tokens that expanded to nothing.
- Risks: complexity is high and many invariants are asserted. Comments acknowledge incomplete PP coverage (`#pragma`, `#include`, skipped regions), partial support for macro-argument slices, and failure modes when parser truncates token streams. Mapping logic is performance-sensitive and easy to break.
- Study notes: this file underpins almost everything in the Syntax subsystem. The most important concept is that mappings are between spelled token intervals in files and expanded token intervals in the preprocessed stream, with empty mappings representing elided spelled text.

## `sources/llvm-project/clang/lib/Tooling/Syntax/Tree.cpp`
- Purpose: implements syntax node/tree storage, mutation-time child linking, invariants, dumping, and list utilities.
- Important symbols: `syntax::Node`, `syntax::Leaf`, `syntax::Tree`, `Tree::appendChildLowLevel/prependChildLowLevel/replaceChildRangeLowLevel`, `Node::dump()`, `dumpTokens()`, invariant checks, `findFirstLeaf()`, `findLastLeaf()`, `findChild()`, and `List` element/delimiter helpers.
- Dependencies: `Nodes.h`, token manager text access, and `BitVector` for pretty-print indentation.
- Integration: this is the core runtime representation manipulated by build, synthesis, mutation, and replacement code.
- Risks: low-level mutation APIs are assertion-heavy and require strict sibling/parent/role invariants; replacing a child range marks the ancestry as synthesized by clearing `Original`; list semantics depend on `NodeKind`-specific delimiter/termination rules.
- Study notes: `replaceChildRangeLowLevel()` is the central primitive for structural edits. Also note the distinction between `Original` and `CanModify`: a node can be original but unmodifiable if it has no stable spelled backing.

## `sources/llvm-project/clang/lib/Tooling/Tooling.cpp`
- Purpose: main standalone tooling runtime for building compiler invocations, executing frontend actions, managing VFS overlays, and running tools over compilation database entries or in-memory code.
- Important symbols: driver/invocation helpers `newDriver()`, `getCC1Arguments()`, `newInvocation()`, `getSyntaxOnlyToolArgs()`; `runToolOnCode*()` helpers; path/argument utilities `getAbsolutePath()`, `addTargetAndModeForProgramName()`, `addExpandedResponseFiles()`; `ToolInvocation`; `FrontendActionFactory::runInvocation()`; `ClangTool`; `buildASTFromCodeWithArgs()`.
- Dependencies: Clang driver, diagnostics, compiler frontend, VFS, compilation database, adjusters, `ASTUnit`, and `PCHContainerOperations`.
- Integration: this is the execution backbone used by most tooling/refactoring layers in this subset, including `StandaloneExecution.cpp`.
- Behavior notes: `ClangTool` overlays an in-memory filesystem, applies argument adjusters, injects the resource dir, iterates compile commands per file, and restores working directory afterward. `ToolInvocation` can handle direct `-cc1` invocations or build a driver compilation first.
- Risks: complex environment-sensitive behavior around working directories, response files, offload compilations, and compile command multiplicity. Many errors are surfaced via diagnostics or stderr, not structured results. Some comments call out structural duplication and thread-hostile `chdir` behavior.
- Study notes: for understanding tooling execution, focus on the layering: `ClangTool` prepares commands/filesystems, `ToolInvocation` turns one command into a `CompilerInvocation`, and `FrontendActionFactory` actually runs the action.

## `sources/llvm-project/clang/lib/Tooling/Transformer/CMakeLists.txt`
- Purpose: build definition for the `clangTransformer` library.
- Important configuration: sources are `Parsing.cpp`, `RangeSelector.cpp`, `RewriteRule.cpp`, `SourceCode.cpp`, `SourceCodeBuilders.cpp`, `Stencil.cpp`, `Transformer.cpp`.
- Link dependencies: `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`, `clangToolingCore`, `clangToolingRefactoring`; LLVM components include `FrontendOpenMP` and `Support`.
- Build integration: `DEPENDS omp_gen` again ties the target to generated OpenMP artifacts.
- Study notes: compared with `clangToolingSyntax`, this target sits higher in the stack and links the refactoring library.

## `sources/llvm-project/clang/lib/Tooling/Transformer/Parsing.cpp`
- Purpose: parses textual `RangeSelector` expressions used by the Transformer subsystem.
- Important symbols: `ParseState`, `ParseProgress`, `ParseError`, selector registries `getUnaryStringSelectors()`, `getUnaryRangeSelectors()`, `getBinaryStringSelectors()`, `getBinaryRangeSelectors()`, and parser helpers `parseChar()`, `parseId()`, `parseStringId()`, `parseSingle()`, `parsePair()`, `parseRangeSelectorImpl()`, `parseRangeSelector()`.
- Dependencies: `RangeSelector` API functions like `name`, `node`, `before`, `after`, `between`, `merge`, etc.; LLVM `StringMap`, `Expected`, and `ErrorInfo`.
- Integration: converts a small DSL string into a composed `RangeSelector` object for transformer rules.
- Grammar shape: identifiers name operators; string arguments are quoted but unescaped; operators are either unary or binary over string ids or nested selectors.
- Risks: parser is hand-written and intentionally separate from the AST matcher parser; strings do not support escaping; unknown operator names and any trailing junk are hard errors with position/excerpt reporting.
- Study notes: this is a compact recursive-descent parser. The registry maps are the effective language definition for supported selector operators.
