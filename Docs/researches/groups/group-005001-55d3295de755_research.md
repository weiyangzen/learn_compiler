## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/BugSuppression.cpp`
- Purpose: implements `BugSuppression::isSuppressed`, mapping bug report locations to `[[clang::suppress]]` ranges found in AST declarations/statements.
- Important symbols:
  - `hasSuppression(const Decl *)` / `hasSuppression(const AttributedStmt *)`: currently only honor plain non-GSL suppressions with no diagnostic identifiers.
  - `CacheInitializer : DynamicRecursiveASTVisitor`: walks a declaration once and records suppression `SourceRange`s into `CachedSuppressionLocations`.
  - `preferTemplateDefinitionForTemplateSpecializations(...)`: rewrites class/function template specializations back to primary/partial-specialization definitions so template-level suppressions apply to instantiated code.
  - `fullyContains(...)`: range containment that works across macro locations via `SourceManager::isBeforeInTranslationUnit`.
- Dependencies: `BugReport`, `PathDiagnosticLocation`, Clang AST attrs/statements/decls, LLVM time profiler.
- Integration role: sits on bug emission path; converts a `BugReport` location or uniqueing location into a containment query against cached suppression ranges on the relevant declaration chain.
- Risks:
  - checker-name / hashtag filtering is unimplemented despite API comments.
  - fallback to `TranslationUnitDecl` if `DeclWithIssue` is missing is explicitly called out as slow and undesirable.
  - range semantics around macros/attributed statements are carefully hand-rolled; future AST/source-location behavior changes could break suppression boundaries.
- Study notes: the template-specialization remapping is the subtle part; it exists to make lexical-parent walking find suppressions on inline template definitions rather than instantiated namespace contexts.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CMakeLists.txt`
- Purpose: defines the `clangStaticAnalyzerCore` library build for the Static Analyzer core.
- Important configuration:
  - `LLVM_LINK_COMPONENTS`: `FrontendOpenMP`, `Support`.
  - `add_clang_library(clangStaticAnalyzerCore ...)`: enumerates all core analyzer implementation units, including `BugSuppression.cpp`, `CallEvent.cpp`, `CoreEngine.cpp`, state/store/constraint machinery, diagnostics backends, and solver integrations.
  - `LINK_LIBS`: major Clang dependencies such as `clangAST`, `clangAnalysis`, `clangFrontend`, `clangLex`, `clangToolingCore`, `clangUnifiedSymbolResolution`.
  - `DEPENDS omp_gen`: generated OpenMP artifacts must exist before this target.
- Integration role: this is the composition point for the core analyzer library; file membership here shows what is considered part of core path-sensitive infrastructure.
- Risks:
  - source list is manual, so omissions/additions can silently break linkage or feature registration.
  - broad link surface means API churn in AST/analysis/frontend libraries propagates here quickly.
- Study notes: useful as a subsystem map; this directory is the central engine layer, not individual checker implementations.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallDescription.cpp`
- Purpose: implements declarative call matching used by checkers to recognize functions/methods across C/C++/ObjC-adjacent analysis paths.
- Important symbols:
  - `CallDescription::CallDescription(...)`: normalizes required arg/param counts; `RequiredParams` defaults to `RequiredArgs`.
  - `matches(const CallEvent &)`, `matchesAsWritten(const CallExpr &)`: runtime-vs-spelling matching entrypoints.
  - `matchNameOnly`, `matchQualifiedNameParts`: fast identifier-pointer comparison first, string fallback for operators/ctors/dtors, and namespace/record qualifier matching.
  - `matchesImpl(...)`: enforces `Mode` (`SimpleFunc`, `CXXMethod`, `CLibrary`, `CLibraryMaybeHardened`) and arg/param count rules.
  - `CallDescriptionSet`: compact container over multiple descriptions with `lookup`/`lookupAsWritten`.
- Dependencies: `CallEvent`, `CheckerContext::isCLibraryFunction`, `CheckerContext::isHardenedVariantOf`, Clang decl/name APIs.
- Integration role: central matcher utility for many checkers; separates “call identity” logic from checker transfer functions.
- Risks:
  - ObjC message support is explicitly absent in `matches`.
  - qualified-name matching skips unrelated contexts while walking upward, which is intentional but may surprise readers expecting strict adjacency.
  - hardened C-library mode accepts `__foo_chk` and `__builtin___foo_chk`, so checker authors need to understand count semantics.
- Study notes: the distinction between `RequiredArgs` and `RequiredParams` matters for old-style C declarations and hardened wrappers.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CallEvent.cpp`
- Purpose: implements `CallEvent` and concrete subclasses representing symbolic calls, plus runtime-definition lookup, invalidation rules, argument binding, and call reconstruction.
- Important symbols:
  - Base helpers: `getResultType`, `hasNonZeroCallbackArg`, `hasVoidPointerToNonConstArg`, `invalidateRegions`, `getProgramPoint`, `getReturnValueUnderConstruction`.
  - Binding helpers: `processArgument`, `castArgToParamTypeIfNeeded`, `addParameterValuesToBindings`.
  - Runtime dispatch: `AnyFunctionCall::getRuntimeDefinition`, `SimpleFunctionCall::getRuntimeDefinition`, `CXXInstanceCall::getRuntimeDefinition`, `ObjCMethodCall::getRuntimeDefinition`.
  - Object-sensitive behaviors: `CXXInstanceCall::getCXXThisVal`, `getDeclForDynamicType`, `getExtraInvalidatedValues`; constructor/destructor specializations preserve or suppress invalidation differently.
  - ObjC caches: global `PrivateMethodCache` keyed by `(interface, selector, class/instance)` accelerates private/runtime lookup.
  - `CallEventManager`: factory methods `getSimpleCall`, `getCall`, `getCaller`; clears ObjC method cache in constructor.
- Dependencies: AST declarations/expressions, CFG/CFGStmtMap, `AnalysisDeclContext`, CTU (`CrossTranslationUnitContext`), dynamic type APIs, store/region/state managers, `CheckerContext`, `ExprEngine`.
- Integration role: this is the analyzer’s canonical abstraction for “a call”; checkers, inlining, invalidation, devirtualization, CTU import, and stack-frame initialization all route through here.
- Risks:
  - many heuristics are name-based (`pthread_setspecific`, CF/CG/NS patterns, `NoCopy` suffixes), so precision depends on ABI/API naming conventions.
  - global `PrivateMethodCache` is process-wide and only reset by `CallEventManager`; comments note possible concurrency/lifetime concerns.
  - some unsupported edges are documented: variadic binding, overloaded `->*`, incomplete block return typing, allocator arg modeling.
  - CTU behavior is gated by options and can silently return no runtime definition on import failure.
- Study notes: focus first on `invalidateRegions`, `getRuntimeDefinition`, and `CallEventManager::getCall/getCaller`; they define most downstream checker semantics.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/Checker.cpp`
- Purpose: minimal implementation unit for checker base plumbing.
- Important symbols:
  - `int ImplicitNullDerefEvent::Tag;`: out-of-line static storage definition.
  - `CheckerBase::getDebugTag()`: defaults to `getName()`.
  - `CheckerBackend::printState(...)`: default no-op state printer.
- Dependencies: only `Checker.h`.
- Integration role: supplies required definitions for linker completeness and default backend behavior used by checker infrastructure.
- Risks: none substantial in this file; behavior is intentionally minimal.
- Study notes: most checker mechanics live elsewhere (`CheckerManager`, registry, headers); this file is mostly ABI glue.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerContext.cpp`
- Purpose: implements helper queries exposed to path-sensitive checkers.
- Important symbols:
  - `getCalleeDecl`, `getCalleeName`, `getDeclDescription`: convenience wrappers over call expressions/declarations.
  - `isCLibraryFunction(...)`: identifies libc-style functions via builtin metadata, declaration context (`TU` or `std` namespace), visibility, and a few name-shape rules.
  - `isHardenedVariantOf(...)`: exact matcher for `__foo_chk` / `__builtin___foo_chk`.
  - `getMacroNameOrSpelling(...)`: returns immediate macro name for macro locations, spelling otherwise.
  - `isGreaterOrEqual`, `isNegative`: symbolic comparison helpers built on `evalComparison`.
- Dependencies: `Builtins`, `Lexer`, `ProgramState`/`SValBuilder`, `FunctionDecl`, AST/decl APIs.
- Integration role: reusable checker-side utilities, especially for call classification and simple constraint queries.
- Risks:
  - `isCLibraryFunction` combines builtin fuzzy matching with ordinary identifier matching; false positives are reduced but not impossible for inline/external functions.
  - comparison helpers only succeed when values can be resolved as `NonLoc` after a load; otherwise they quietly return false.
- Study notes: `isCLibraryFunction` is foundational because `CallDescription` relies on it for CLibrary matching.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerHelpers.cpp`
- Purpose: provides small recursive AST predicates and utility conversions used by checkers.
- Important symbols:
  - Structural queries: `containsMacro`, `containsEnum`, `containsStaticLocal`, `containsBuiltinOffsetOf`.
  - `parseAssignment`: extracts `(VarDecl, RHS Expr)` from either assignment statements or single-decl initializers.
  - `getNullabilityAnnotation`: reads `AttributedType` nullability into analyzer enum.
  - `tryExpandAsInteger`: expands a macro definition to an integer literal, stripping parens and optional leading minus.
  - `operationKindFromOverloadedOperator`: maps `OverloadedOperatorKind` to unary/binary operator enums using generated operator tables.
  - `getPointeeVal`, `isWithinStdNamespace`.
- Dependencies: AST decl/expr nodes, `Preprocessor`, `ProgramState`, generated operator definition headers.
- Integration role: shared building blocks for checker implementations, avoiding repeated AST-recursion boilerplate.
- Risks:
  - recursive traversals are simple and potentially expensive on large expressions.
  - `parseAssignment` assumes `DeclStmt` is single-decl and asserts accordingly.
  - macro integer expansion only handles definitions ending in a literal token; complex macro expressions are intentionally unsupported.
- Study notes: `operationKindFromOverloadedOperator` is table-driven and worth remembering when studying operator-related checkers.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerManager.cpp`
- Purpose: central dispatcher/registry runtime for analyzer callbacks, spanning AST-only and path-sensitive checker hooks.
- Important symbols:
  - `hasPathSensitiveCheckers()`: cheap feature gate over callback vectors.
  - AST callbacks: `runCheckersOnASTDecl`, `runCheckersOnASTBody` with decl-kind caching.
  - Generic dispatcher template: `expandGraphWithCheckers`, which pipelines `ExplodedNodeSet`s through checker callbacks.
  - Per-hook context structs: `CheckStmtContext`, `CheckObjCMessageContext`, `CheckCallContext`, `CheckLocationContext`, `CheckBindContext`, `CheckBlockEntranceContext`, `CheckBeginFunctionContext`, `CheckBranchConditionContext`, `CheckNewAllocatorContext`, `CheckDeadSymbolsContext`.
  - Stateful hooks: `runCheckersForRegionChanges`, `runCheckersForPointerEscape`, `runCheckersForEvalAssume`, `runCheckersForEvalCall`.
  - Registration methods: `_registerForPreStmt`, `_registerForPostCall`, etc.
  - Caching: `getCachedStmtCheckersFor`.
- Dependencies: `Checker`, `CheckerContext`, `ExprEngine`, `ProgramPoint`, `CallEvent`, `SVals`, LLVM time profiler.
- Integration role: this is the execution bus between `ExprEngine/CoreEngine` and concrete checker callbacks; it creates tagged program points, checker contexts, and node builders.
- Risks:
  - `EvalCall` assumes at most one checker evaluates a call; enforced by debug-only assertion, less strict in release.
  - many callback paths clone `CallEvent`/`ObjCMethodCall` with new state per predecessor, so correctness depends on those clone semantics.
  - cached stmt/decl checker lookup keys on class/kind only; per-node dynamic filtering must already be encoded in registration predicates.
- Study notes: understand `expandGraphWithCheckers` first; most hook runners are thin wrappers around it plus the right `ProgramPoint`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerRegistryData.cpp`
- Purpose: maintains registry metadata for available checkers/packages/options and prints user-facing help.
- Important symbols:
  - dump helpers for `CmdLineOption`, `CheckerInfo`, `PackageInfo`.
  - `getMutableCheckersForCmdLineArg`: binary-searches sorted checker list and expands package names using `PackageSizes`.
  - printers: `printCheckerWithDescList`, `printEnabledCheckerList`, `printCheckerOptionList`.
  - helper `isInPackage` and `PackageSeparator='.'`.
- Dependencies: `CheckerRegistryData.h`, `AnalyzerOptions`, `checker_registry::binaryFind`, LLVM `Twine`, `StringMap`.
- Integration role: bridges static checker metadata to CLI/UI behavior such as `-analyzer-checker-help` and option help output.
- Risks:
  - relies on sorted `Checkers` and correct `PackageSizes`; bad registry construction would break lookup ranges.
  - visibility rules for hidden/alpha/developer options are encoded here, so policy changes require careful edits.
- Study notes: this file is presentation/lookup logic only; it does not instantiate or execute checkers.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CommonBugCategories.cpp`
- Purpose: defines shared category strings for bug reports.
- Important symbols: constants in `clang::ento::categories`, e.g. `LogicError`, `MemoryError`, `UnixAPI`, `SecurityError`, `CXXObjectLifecycle`.
- Dependencies: only `CommonBugCategories.h`.
- Integration role: centralizes category labels so checkers can reuse stable strings.
- Risks: category strings are part of user-visible diagnostics; renames can affect tooling/tests.
- Study notes: purely data, but relevant for report taxonomy consistency.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ConstraintManager.cpp`
- Purpose: implements common `ConstraintManager` control flow for assumptions and null checks, leaving solver-specific internals to subclasses.
- Important symbols:
  - `checkNull`: turns a `SymbolRef` into `loc::MemRegionVal` or `nonloc::SymbolVal`, then queries `assumeDual`.
  - `assumeDualImpl`: shared recursion-safe wrapper around assumption lambdas, with `AssumeStack` fixpoint detection and posterior-overconstraint handling.
  - `assumeDual`, `assumeInclusiveRangeDual`, `assume`, `assumeInclusiveRange`.
- Dependencies: `ProgramState`, `MemRegion`, `SVals`, `llvm::scope_exit`.
- Integration role: this is the common safety/contract layer used by concrete constraint managers (range, SMT, simple).
- Risks:
  - recursion prevention returns `{State, State}` on revisiting the same state, so solver implementers must understand the fixpoint semantics.
  - when both true/false branches are infeasible, it returns a duplicated posteriorly-overconstrained state rather than nulls to preserve API expectations.
- Study notes: the API contract around infeasible states is easy to miss and affects checker assumptions about nullability of returned states.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CoreEngine.cpp`
- Purpose: drives the path-sensitive worklist algorithm over CFG/program points, delegating semantic transfer to `ExprEngine`.
- Important symbols:
  - `generateWorkList`: selects exploration strategy from `AnalyzerOptions`.
  - `CoreEngine::ExecuteWorkList`: initializes root/start edge, processes STU worklist, optionally runs separate CTU worklist budget.
  - `dispatchWorkItem`: main program-point dispatcher.
  - CFG handlers: `HandleBlockEdge`, `HandleBlockEntrance`, `HandleBlockExit`, `HandleCallEnter`, `HandleBranch`, `HandleCleanupTemporaryBranch`, `HandleStaticInit`, `HandlePostStmt`, `HandleVirtualBaseBranch`.
  - node/worklist helpers: `makeNode`, `enqueueStmtNode`, `enqueueEndOfFunction`, `getCompletedIterationCount`.
  - `NodeBuilder::generateNode`: creates transitions while updating frontier bookkeeping.
- Dependencies: `ExprEngine`, `WorkList`, `ExplodedGraph`, CFG/AST program points, analyzer options, function summaries, time profiler.
- Integration role: core control-flow executor of the analyzer; it owns traversal order, step budgets, CFG progression, and end-of-path handling.
- Risks:
  - CTU step budget is derived from STU steps via percentage/minimum options; tuning mistakes can starve or flood imported analysis.
  - several CFG terminators are hardcoded by `StmtClass`; unsupported/new terminator kinds would trip `llvm_unreachable`.
  - entry-block assumptions are strict (`empty`, one successor).
- Study notes: separate “control” from “semantics”: `CoreEngine` decides where to go next; `ExprEngine` decides what states/transitions mean.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicExtent.cpp`
- Purpose: tracks symbolic/dynamic object sizes in `ProgramState` and derives element counts and offset-adjusted extents.
- Important symbols:
  - `DynamicExtentMap` program-state map from `MemRegion*` to `DefinedOrUnknownSVal`.
  - Queries: `getDynamicExtent`, `getElementExtent`, `getDynamicElementCount`, `getDynamicExtentWithOffset`, `getDynamicElementCountWithOffset`.
  - Mutator: `setDynamicExtent`.
  - Liveness helper: `markAllDynamicExtentLive`.
- Dependencies: `MemRegion`, `ProgramState`, `SValBuilder`, `SymbolManager`, constant array type queries.
- Integration role: used by checkers/modeling code that reason about buffer sizes, especially for bounds and memory APIs.
- Risks:
  - zero-sized element types special-case to constant-array element count; odd/incomplete types may degrade to `UnknownVal`.
  - offset-aware extent only works for concrete region offsets; symbolic offsets return unknown.
- Study notes: extents are normalized via `StripCasts`, so region aliasing through casts intentionally shares size metadata.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/DynamicType.cpp`
- Purpose: stores and prints dynamic type / cast knowledge for regions and Objective-C class objects.
- Important symbols:
  - Program-state containers: `DynamicTypeMap`, `DynamicCastMap`, `DynamicClassObjectMap`, plus `CastSet`.
  - Queries: `getDynamicTypeInfo`, `getRawDynamicTypeInfo`, `getDynamicCastInfo`, `getClassObjectDynamicTypeInfo`.
  - Mutators: `setDynamicTypeInfo`, `setDynamicTypeAndCastInfo`, `setClassObjectDynamicTypeInfo`.
  - GC/liveness: `removeDeadTypes`, `removeDeadCasts`, `removeDeadClassObjectTypes`.
  - JSON dump path: `printDynamicTypeInfoJson` and supporting `printJson*` helpers.
- Dependencies: `ProgramState`, `MemRegion`, `SymExpr`, `JsonSupport`, LLVM streams.
- Integration role: supports devirtualization, cast reasoning, and debug/state visualization.
- Risks:
  - `unbox` strips pointers/references repeatedly before cast comparison, which is important but easy to misuse mentally.
  - `setDynamicTypeAndCastInfo` updates the dynamic type only on successful casts; failed casts still accumulate cast-history entries.
  - dead-entry pruning keys by liveness of region/symbol map keys, not by internal payload symbols.
- Study notes: `DynamicTypeInfo` is “most likely type”, not guaranteed exact type; callers must respect `canBeASubClass()`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/EntryPointStats.cpp`
- Purpose: implements per-entry-point statistics collection and CSV export for analyzer runs.
- Important symbols:
  - process-global `Registry` holding stat definitions and `Snapshot`s.
  - stat classes: `CounterEPStat`, `UnsignedMaxEPStat`, `UnsignedEPStat`.
  - lifecycle: `EntryPointStat::lockRegistry`, `takeSnapshot`, `dumpStatsAsCSV`.
  - helpers: `checkStatName`, `consumeExplicitlySetStats`, `consumeMaxAndCounterStats`, `getUSR`.
  - `Registry::Snapshot::dumpAsCSV`: outputs `USR,File,DebugName,...`.
- Dependencies: `AnalysisDeclContext`, USR generation, LLVM managed statics, file system/raw streams.
- Integration role: instrumentation facility for recording analyzer metrics keyed by analyzed declaration.
- Risks:
  - registry is global and locked after setup; late registration asserts.
  - snapshot storage holds raw `Decl*`; cleanup depends on `ASTContext::AddDeallocation` hook to avoid stale pointers.
  - CSV field order depends on sorted stat registration and `enumerateStatVectors` ordering.
- Study notes: explicit-set stats differ from max/counter stats because “unset” is meaningful and serialized as empty CSV cells.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/Environment.cpp`
- Purpose: implements expression-value environment storage for program states, including transparent-expression canonicalization and dead-binding cleanup.
- Important symbols:
  - `ignoreTransparentExprs`: strips parens plus wrappers like `OpaqueValueExpr`, `ExprWithCleanups`, `ConstantExpr`, `CXXBindTemporaryExpr`, `SubstNonTypeTemplateParmExpr`.
  - `EnvironmentEntry`: key is `(normalized Expr*, StackFrame*)`.
  - `Environment::lookupExpr`, `Environment::getSVal`: returns constants directly for many literal/trait expression kinds, otherwise looks up bindings.
  - `EnvironmentManager::bindExpr`: adds/removes expr bindings; `Invalidate` controls unknown-value removal.
  - `EnvironmentManager::removeDeadBindings`: rebuilds the environment with only live block-expression bindings and marks reachable symbols live.
  - `Environment::printJson`: structured debugger dump grouped by location context.
- Dependencies: AST expressions/statements, `AnalysisDeclContext`, `ProgramState`, `SValBuilder`, `SymbolReaper`, `ScanReachableSymbols`.
- Integration role: one of the core `ProgramState` components, tracking symbolic values of expressions across CFG execution.
- Risks:
  - canonicalization is recursive and assumes the listed wrappers are exhaustive; missed transparent wrappers could fragment bindings.
  - dead-binding removal intentionally reconstructs the whole map, so performance depends on environment size.
- Study notes: the environment is keyed by stack frame, not just expression pointer, which is essential for inlined calls and recursion.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExplodedGraph.cpp`
- Purpose: implements analyzer graph nodes/graph storage, node reclamation, diagnostics-oriented statement lookup, and graph trimming.
- Important symbols:
  - reclamation logic: `shouldCollect`, `collectNode`, `reclaimRecentlyAllocatedNodes`.
  - `ExplodedNode::NodeGroup`: compact predecessor/successor storage using pointer-or-vector representation.
  - diagnostic helpers: `getCFGBlock`, `getStmtForDiagnostics`, `getNextStmtForDiagnostics`, `getPreviousStmtForDiagnostics`, `getCurrentOrPreviousStmtForDiagnostics`.
  - graph creation: `getNode`, `createUncachedNode`.
  - `trim(...)`: two-pass sink-to-root reduction preserving forward/inverse node maps.
- Dependencies: AST stmt/expr classes, `ProgramPoint`, `CallEvent`, `ProgramState`, `ParentMap`, LLVM folding sets and pointer unions.
- Integration role: persistent state-space graph backing symbolic execution, bug paths, and pruning/compaction.
- Risks:
  - reclamation criteria are subtle and tuned for diagnostic quality; changing them can reduce memory but harm path notes or re-execution behavior.
  - `trim` is explicitly described as overcomplicated two-pass legacy logic.
  - `getStmtForDiagnostics` special-cases autosynthesized bodies by walking up to the first real call site.
- Study notes: `shouldCollect` is the key policy function; it encodes which nodes are semantically expendable versus needed for replay and diagnostics.
