## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Checkers.td`
- Purpose: TableGen manifest for static analyzer packages and checker frontends. It defines checker names, package hierarchy, help text, documentation status, hidden/modeling status, dependencies, weak dependencies, and per-checker/package command-line options.
- Important symbols/configuration: `Package`, `Checker`, `ParentPackage`, `Dependencies`, `WeakDependencies`, `CheckerOptions`, `PackageOptions`, `Documentation`, `Hidden`. Notable package trees include `alpha`, `optin`, `core`, `unix`, `cplusplus`, `security`, `osx`, `apiModeling`, `debug`, `taint`, `webkit`, `fuchsia`, `llvm`.
- Integration role: This feeds generated artifacts such as `Checkers.inc`, which `AnalyzerOptions::getRegisteredCheckers()` / `getRegisteredPackages()` consume. It is also the source of checker option metadata exposed through `-analyzer-config`.
- Dependencies: Explicit checker dependency graph is encoded here, e.g. `DynamicTypeChecker -> DynamicTypePropagation`, `MallocChecker -> DynamicMemoryModeling`, `GenericTaintChecker -> TaintPropagationChecker`, `DebugIteratorModeling -> {DebugContainerModeling, IteratorModeling}`. Hidden modeling checkers underpin many diagnostic checkers.
- Risks: Ordering comments matter (`StreamChecker` must appear before `StdCLibraryFunctionsChecker`); mis-declared dependencies or option defaults change analyzer behavior globally. Hidden/modeling checkers being always-on or dependency-enabled makes silent behavior shifts easy.
- Study notes: Read this as the analyzer’s public registry and option schema, not implementation. Pay attention to which checkers are `Hidden`, `NotDocumented`, `InAlpha`, or `WeakDependencies`, because those determine enablement semantics and whether a checker is diagnostic vs modeling.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/MPIFunctionClassifier.h`
- Purpose: Declares a classifier that recognizes MPI API names and groups them by semantic category for MPI-specific analysis.
- Important symbols/configuration: `MPIFunctionClassifier(ASTContext&)`, query methods like `isMPIType`, `isNonBlockingType`, `isPointToPointType`, collective subtype predicates (`isScatterType`, `isReduceType`, `isBcastType`), wait helpers (`isMPI_Wait`, `isWaitType`), and initialization helpers `identifierInit` / `init*Identifiers`.
- Dependencies: Uses `ASTContext` and `IdentifierInfo` via `CheckerContext.h`; relies on Clang identifier interning rather than string comparison at use sites.
- Integration role: Likely used by the MPI checker to cheaply classify calls once `IdentifierInfo*` is available from analyzed declarations/calls.
- Risks: Classification is string-list based and header-only declarations show fixed capacities in `SmallVector`; missing MPI API variants or future MPI additions would silently reduce coverage. The classifier distinguishes subfamilies, so incomplete initialization can misroute checker logic.
- Study notes: The dedicated `IdentifierInfo *IdentInfo_MPI_*` members suggest implementation compares pointer identity, not names, after one-time AST-context initialization.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/SValExplainer.h`
- Purpose: Provides human-readable explanations for symbolic values (`SVal`, `SymExpr`, `MemRegion`) used in diagnostics and debugging.
- Important symbols/configuration: `SValExplainer : FullSValVisitor<SValExplainer, std::string>`, helpers `printCFGElementRef`, `printStmt`, `isThisObject(...)`, and many `Visit*` overloads for symbolic regions, symbolic expressions, concrete ints, vars, fields, ObjC ivars, C++ temp/base objects, etc.
- Dependencies: Pulls from AST (`Attr.h`, `DeclCXX.h`), path-sensitive engine (`SValVisitor.h`), LLVM string/raw stream utilities, `ProgramStateRef`, `ASTContext`.
- Integration role: Converts internal symbolic state into text like “initial value of variable 'x'” for bug reports or explanatory notes. It bridges analyzer internals and user-facing diagnostics.
- Risks: Fallback `VisitSVal`, `VisitSymExpr`, and `VisitMemRegion` emit “unsupported” messages, so new symbolic forms degrade diagnostics unless explicitly taught here. Several TODOs note unhandled `IntSymExpr` and `SymbolCast`.
- Study notes: Special-case handling for `'this'` and ObjC object pointers avoids awkward phrasing; the class cares about diagnostic quality, not just dumping IR-like structures.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Taint.h`
- Purpose: Declares the core taint-tracking API used by taint-producing and taint-consuming checkers.
- Important symbols/configuration: `TaintTagType`, `TaintTagGeneric`, `addTaint`, `removeTaint`, `addPartialTaint`, `isTainted`, `getTaintedSymbols`, `printTaint`, `dumpTaint`. Overloads exist for `Expr`, `SVal`, `SymbolRef`, and `MemRegion`.
- Dependencies: Uses `ProgramStateRef`, `BugReporterVisitors.h`, and path-sensitive symbolic primitives. Taint is represented as analyzer state, not as AST annotations.
- Integration role: Shared utility layer for `TaintPropagationChecker`, `GenericTaintChecker`, `TaintedAllocChecker`, `TaintedDivChecker`, and any checker that wants taint-aware reasoning.
- Risks: Multiple overload sets and “partial taint” support imply subtle region-vs-symbol semantics; incorrect choice can under- or over-taint. `TaintTagType` allows multiple taint classes, but most APIs default to generic taint, so callers must opt into precision.
- Study notes: The `getTaintedSymbolsImpl(..., returnFirstOnly)` family suggests public helpers are built on a common traversal engine with optimized early-exit behavior.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Analyses.def`
- Purpose: Macro-driven registry of analyzer backends and modes: constraint managers, diagnostic output formats, purge modes, and function inlining modes.
- Important symbols/configuration: `ANALYSIS_CONSTRAINTS`, `ANALYSIS_DIAGNOSTICS`, `ANALYSIS_PURGE`, `ANALYSIS_INLINING_MODE`. Entries include `RangeConstraints`, `Z3Constraints`, `HTML`, `PLIST`, `SARIF`, `TEXT`, `PurgeStmt`, `PurgeBlock`, `PurgeNone`, `All`, `NoRedundancy`.
- Integration role: Included by `AnalyzerOptions.h` to generate enums; likely also used in implementation files to generate flag parsing / factory dispatch.
- Dependencies: Relies on includer-defined macros; this is metadata only.
- Risks: Typos here propagate into enum values, command-line flags, and factory binding. The Z3 entry’s description contains a typo (“contraint”), which is user-visible metadata.
- Study notes: This is a standard LLVM `.def` pattern: one file, many inclusion contexts, no standalone declarations beyond macro invocations.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.def`
- Purpose: Canonical schema for `-analyzer-config` options, including names, types, descriptions, defaults, and options whose defaults depend on high-level analyzer mode.
- Important symbols/configuration: `ANALYZER_OPTION`, `ANALYZER_OPTION_DEPENDS_ON_USER_MODE`. Defines booleans controlling CFG construction, inlining, pruning, Z3 crosscheck, CTU, loop treatment, fix-its, symbolic casts, generated-file suppression, address-space suppression; unsigned thresholds; string modes/paths.
- Dependencies: Must be included after `AnalyzerOptions.h`; comments note `clang/docs/tools/generate_analyzer_options_docs.py` depends on file structure.
- Integration role: Generates fields in `AnalyzerOptions`, known-config validation, and likely docs/accessors elsewhere. It is the single source of truth for non-checker analyzer config.
- Risks: This file mixes semantic defaults and public docs; changing defaults here changes global analyzer behavior. Several option descriptions note deprecation or interaction with other settings, so incorrect edits can create incompatible flag behavior.
- Study notes: `UserMode` is intentionally first because other defaults depend on it; options like `IPAMode` and `MaxNodesPerTopLevelFunction` are mode-sensitive.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.h`
- Purpose: Defines analyzer-wide option enums, the `AnalyzerOptions` storage class, helper parsing APIs for checker options, and inline access to generated checker/package lists.
- Important symbols/configuration: enums `AnalysisConstraints`, `AnalysisDiagClients`, `AnalysisPurgeMode`, `AnalysisInliningMode`, `CXXInlineableMemberKind`, `IPAKind`, `ExplorationStrategyKind`, `UserModeKind`, `CTUPhase1InliningKind`; utility `PositiveAnalyzerOption`; main class `AnalyzerOptions`.
- Dependencies: Includes `Analyses.def`, `AnalyzerOptions.def`, `Checkers.inc`; depends on LLVM containers/string utilities and `PathDiagnostic` consumer options.
- Integration role: Central runtime config object used by checker management, bug reporting, path exploration, CTU, Z3 crosscheck, and diagnostic output. Also exposes `getRegisteredCheckers()` / `getRegisteredPackages()` from generated TableGen output.
- Risks: Public `Config` table is a mutable string map with a TODO saying it should not be public. `isUnknownAnalyzerConfig()` builds and sorts a static flag table; config-name correctness depends on `.def` content. Bitfields and many defaults make construction-sensitive behavior easy to miss.
- Study notes: Checker option APIs (`getCheckerBooleanOption`, `getCheckerIntegerOption`, `getCheckerStringOption`) support package-parent lookup, which matters because `Checkers.td` defines package-level options too.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugReporter.h`
- Purpose: Core bug-reporting abstraction layer for the static analyzer, covering report objects, equivalence-class deduplication, reporter orchestration, and report-to-diagnostic generation.
- Important symbols/configuration: `BugReport`, `BasicBugReport`, `PathSensitiveBugReport`, `BugReportEquivClass`, `BugReporterData`, `BugReporter`, `PathSensitiveBugReporter`, `BugReporterContext`, `DataTag`, `NoteTag`, plus stack-hint helpers `StackHintGenerator` and `StackHintGeneratorForSymbol`.
- Dependencies: Heavy integration with `PathDiagnostic`, `BugType`, `BugReporterVisitors`, suppression, checker manager, exploded graph, program state, symbols, source management, and frontend preprocessor.
- Integration role: Checkers emit `BugReport`s into `BugReporter`; path-sensitive reports accumulate visitors, interesting symbols/regions, invalidations, fix-its, notes, and call-stack hints. Reporter flushes equivalence classes through consumers.
- Risks: Report validity is mutable (`markInvalid` / invalidation records), so visitor ordering and suppression logic directly affect final diagnostics. `PathSensitiveBugReport` owns complex state for interestingness/pruning; misuse can either over-prune or explode path verbosity. `getEndPath` uniqueness note implies multiple visitors overriding final piece can crash.
- Study notes: Distinguish report payload (`BugReport`) from reporting engine (`BugReporter`). `NoteTag` is a notable mechanism for attaching deferred, callback-generated messages to program points.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugReporterVisitors.h`
- Purpose: Declares the visitor framework used to enrich path-sensitive bug traces with custom notes, value tracking, suppression heuristics, and special-purpose explanations.
- Important symbols/configuration: `BugReporterVisitor`, namespace `bugreporter` with `TrackingKind`, `TrackingOptions`, `StoreInfo`, `Tracker`, `ExpressionHandler`, `StoreHandler`, `TrackingBugReporterVisitor`, free helpers `trackExpressionValue`, `trackStoredValue`, `getDerefExpr`. Concrete visitors include `TrackConstraintBRVisitor`, `NilReceiverBRVisitor`, `ConditionBRVisitor`, `LikelyFalsePositiveSuppressionBRVisitor`, `UndefOrNullArgVisitor`, `SuppressInlineDefensiveChecksVisitor`, `TagVisitor`, `NoStateChangeFuncVisitor`, `NoStoreFuncVisitor`.
- Dependencies: Uses program points, SVals, ranged constraints, exploded nodes, call events, path diagnostics, regions, and AST expressions/statements.
- Integration role: This is the analyzer’s diagnostic-explanation toolkit. Checkers attach visitors to `PathSensitiveBugReport`s to recover value origins, explain condition assumptions, suppress known false positives, and summarize no-op callees.
- Risks: Visitor interaction is complex: tracking can add more visitors during traversal; suppression visitors can invalidate reports late; `NoStateChangeFuncVisitor` lazily computes frame modifications and caches by stack frame. Misapplied tracking kind changes pruning and noise profile.
- Study notes: The `Tracker` subsystem is a reusable mini-framework inside the visitor layer. It separates expression tracking from store-note emission and allows checker-specific handlers to override defaults.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugSuppression.h`
- Purpose: Encapsulates user-provided in-source suppression handling for bug reports.
- Important symbols/configuration: `BugSuppression`, `isSuppressed(const BugReport&)`, `isSuppressed(const PathDiagnosticLocation&, const Decl*, DiagnosticIdentifierList)`, `CachedSuppressionLocations`, `EXPECTED_NUMBER_OF_SUPPRESSIONS`.
- Dependencies: Uses `ASTContext`, `Decl`, `PathDiagnosticLocation`, and LLVM dense/small containers.
- Integration role: `BugReporter` owns one `BugSuppression` and consults it when deciding whether a report should be emitted.
- Risks: Suppression lookup is cached per `Decl`; cache invalidity would matter if AST state changed, though this header suggests a read-only analysis-time model. Matching depends on diagnostic identifiers, so category/name stability affects suppression behavior.
- Study notes: Interface is intentionally narrow; suppression policy is centralized here rather than spread across reporters/checkers.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugType.h`
- Purpose: Defines the metadata object that names and categorizes a class of analyzer issues.
- Important symbols/configuration: `BugType`, `CheckerNameInfo = std::variant<CheckerNameRef, const CheckerFrontend *>`, fields `Description`, `Category`, `SuppressOnSink`; convenience class `CheckerFrontendWithBugType`.
- Dependencies: Uses checker infrastructure (`Checker.h`) and shared category strings from `CommonBugCategories.h`.
- Integration role: Each `BugReport` references a `BugType`; `BugReporter` also synthesizes/reuses `BugType`s for basic reports. Checker-origin association is preserved either directly by name or indirectly via checker pointer.
- Risks: Dual representation of checker identity (`variant`) is explicitly described as legacy/temporary complexity. `SuppressOnSink` changes emission semantics for reports ending in sink-postdominated nodes.
- Study notes: `CheckerFrontendWithBugType` is a convenience mixin for the common “one checker, one bug type” pattern.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/CommonBugCategories.h`
- Purpose: Declares common category strings for analyzer diagnostics.
- Important symbols/configuration: extern `const char *const` names such as `AppleAPIMisuse`, `CoreFoundationObjectiveC`, `LogicError`, `MemoryRefCount`, `MemoryError`, `UnixAPI`, `CXXObjectLifecycle`, `CXXMoveSemantics`, `SecurityError`, `UnusedCode`, `TaintedData`.
- Dependencies: None beyond namespace structure.
- Integration role: Shared constants used by `BugType` creators to keep category labels consistent across checkers and reports.
- Risks: Pure declarations; correctness depends on matching definitions elsewhere. Renaming categories changes user-visible output and possibly suppression matching.
- Study notes: This header is low-level but important for taxonomy consistency in emitted diagnostics.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/Z3CrosscheckVisitor.h`
- Purpose: Declares a bug-report visitor and oracle used to refute candidate reports with Z3 by replaying path constraints.
- Important symbols/configuration: `Z3CrosscheckVisitor`, nested `Z3Result { IsSAT, Z3QueryTimeMilliseconds, UsedRLimit }`, `addConstraints`, `ConstraintMap Constraints`, `finalizeVisitor`; `Z3CrosscheckOracle` with `Z3Decision { AcceptReport, RejectReport, RejectEQClass }` and `interpretQueryResult`.
- Dependencies: Builds on `BugReporterVisitors.h` and `AnalyzerOptions`; uses `ConstraintMap` from ranged constraint infrastructure.
- Integration role: Attached during bug-report generation when crosschecking is enabled. Visitor collects constraints along a path; oracle applies time/rlimit heuristics across an equivalence class to accept, reject, or abandon further crosschecks.
- Risks: Heuristic thresholds are configuration-sensitive and can reject an entire equivalence class for budget reasons, not just logical unsat. The design couples solver result quality with performance accounting.
- Study notes: The visitor and oracle are separate on purpose: one gathers per-report evidence, the other manages eq-class-level policy.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Checker.h`
- Purpose: Defines the checker registration model, callback adapter templates, checker frontend/backend split, checker-family support, and event dispatch helpers.
- Important symbols/configuration: callback wrapper namespaces `check` and `eval` with adapter templates/classes (`ASTDecl`, `PreStmt`, `PostCall`, `Bind`, `RegionChanges`, `PointerEscape`, `Event`, `Assume`, `Call`, etc.); `CheckerFrontend`, `CheckerBackend`, `CheckerBase`, `Checker<...>`, `CheckerFamily<...>`, `EventDispatcher<EVENT>`, `ImplicitNullDerefEvent`.
- Dependencies: Uses `CheckerManager`, program points, SVals, call wrappers, and LLVM casting.
- Integration role: This is the type-level glue that lets a checker class advertise supported callbacks and be registered into `CheckerManager` without handwritten trampoline code.
- Risks: Many adapters assume the checker implements precisely named methods like `checkPreStmt`, `evalCall`, `checkPointerEscape`; signature mismatches fail at compile time but behavior can still be subtle. `CheckerFrontend::enable()` encodes enabled/disabled state solely by presence of a `CheckerNameRef`.
- Study notes: The frontend/backend split matters: a single `CheckerFamily` backend can expose multiple user-facing checker frontends, while simple `Checker<...>` is both.

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/CheckerManager.h`
- Purpose: Central registry and dispatcher for analyzer checkers across AST and path-sensitive phases.
- Important symbols/configuration: `CheckerManager`, `CheckerFn`, `PointerEscapeKind`, `CheckerNameRef`, `ObjCMessageVisitKind`; registration APIs `getChecker`, `registerChecker`, `_registerFor*`; execution APIs `runCheckersForPreStmt`, `runCheckersForCallEvent`, `runCheckersForRegionChanges`, `runCheckersForPointerEscape`, `runCheckersForEvalCall`, etc.
- Dependencies: Requires AST/preprocessor context, `AnalyzerOptions`, `CheckerRegistryData`, diagnostics engine, exploded graph machinery, program state, regions, call events.
- Integration role: Owns singleton checker instances, tracks current checker name during registration, caches applicable statement/decl checkers, and fans out every analyzer callback to registered checkers.
- Risks: Callback dispatch volume is high, so cache design (`CachedStmtCheckersMap`, `CachedDeclCheckersMap`) is performance-critical. Event infrastructure requires both listeners and a dispatcher; missing dispatcher means events are never emitted. Ordering of registered checkers is implicit in vector insertion order and can affect state transformations.
- Study notes: The manager exposes both AST-time and path-sensitive hooks, so it is the main boundary between frontend-driven registration and engine-driven execution.
