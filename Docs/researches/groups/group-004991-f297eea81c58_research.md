## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckSecuritySyntaxOnly.cpp`
- Purpose: flow-insensitive AST walker that emits security diagnostics for dangerous C/POSIX/ObjC APIs, float loop counters, and unchecked privilege-dropping calls.
- Important symbols: `ChecksFilter` is the feature/registration switchboard; `ReportPolicy` controls Annex K reporting; `WalkAST` dispatches by callee/selector name via `StringSwitch`; `SecuritySyntaxChecker` caches `shouldReportAnnexKRelated()` once per translation unit.
- Dependencies: uses `StmtVisitor`, `BugReporter`, `AnalysisDeclContext`, `AnnexKDetection`, `TargetInfo`, and analyzer registration APIs. `isArc4RandomAvailable()` gates RNG warnings by target triple.
- Integration role: one backend checker serves many frontend checker names through `REGISTER_CHECKER(...)`; `registerDeprecatedOrUnsafeBufferHandling()` also parses checker option `ReportMode` with accepted values `all`, `actionable`, `c11-only`.
- Risks: mostly name/signature-based matching, so wrappers/indirect calls are invisible; several checks only fire on exact prototypes or string literals; `checkUncheckedReturnValue()` only sees discarded top-level `CallExpr`s in `CompoundStmt`; target/platform gating can suppress warnings; Annex K warnings depend on language mode / availability, not call-site intent.
- Study notes: `checkCall_mktemp()` intentionally falls back to `checkCall_mkstemp()` when the stronger checker is off; `strcpy` has one bounded-array/string-literal suppression; ObjC `decodeValueOfObjCType:at:` warning is platform-version gated; diagnostic texts are assembled inline, so behavior is easy to trace from each `checkCall_*`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckerDocumentation.cpp`
- Purpose: documentation-only checker that enumerates nearly all checker callback kinds and their intended semantics for checker authors.
- Important symbols: `CheckerDocumentation` inherits a very broad `Checker<...>` specialization including AST, path-sensitive, event, `eval::Call`, and `eval::Assume` hooks; methods are mostly empty stubs with explanatory comments.
- Dependencies: core checker APIs (`Checker`, `CheckerManager`, `CheckerContext`, `BugType`) and callback-specific types such as `CallEvent`, `ObjCMethodCall`, `ExplodedGraph`, `SymbolReaper`.
- Integration role: registered by `registerCheckerDocumentationChecker()`, but `shouldRegister...()` returns `false`, so it is intentionally off and serves as in-tree reference material rather than active analysis.
- Risks: no runtime behavior, but comments can drift from actual analyzer semantics if callbacks evolve.
- Study notes: useful map of which callbacks are AST-only versus path-sensitive, and when to prefer `check::BranchCondition` over `check::BlockEntrance`, or `check::Pre/PostCall` over `eval::Call`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ChrootChecker.cpp`
- Purpose: path-sensitive checker for CERT POS05-C style misuse of `chroot`, specifically failing to call `chdir("/")` immediately after a successful `chroot`.
- Important symbols: `ChrootKind` state machine (`NO_CHROOT`, `ROOT_CHANGED`, `ROOT_CHANGE_FAILED`, `JAIL_ENTERED`); `REGISTER_TRAIT_WITH_PROGRAMSTATE(ChrootState, ChrootKind)`; `CallDescription` objects for `chroot` and `chdir`; `ChrootInvocationVisitor` adds path notes.
- Dependencies: relies on `eval::Call` to model `chroot/chdir` return/state effects and `check::PreCall` to diagnose subsequent calls. Uses `CallEvent`, `ProgramState`, and bug-report visitor machinery.
- Integration role: simulates both `chroot` success and failure by binding return values `0` and `-1`, then warns if analysis reaches another call while state is `ROOT_CHANGED`.
- Risks: only recognizes literal `"/"` through `StringRegion`; any equivalent path held in variables is missed. It diagnoses on “any other call” rather than proving a jailbreak, so it is policy-oriented and can over-warn. State is coarse and process-global from analyzer perspective.
- Study notes: nice minimal example of checker-local state transitions and visitor-based path annotation; `matchesAny(Call, Chroot, Chdir)` is the suppression point for allowed follow-up calls.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CloneChecker.cpp`
- Purpose: translation-unit-level clone detector that reports exact duplicate code and “suspicious” near-clones suggestive of copy-paste mistakes.
- Important symbols: checker options `MinComplexity`, `ReportNormalClones`, `IgnoredFilesPattern`; mutable `CloneDetector Detector`; bug types `BT_Exact` and `BT_Suspicious`; `reportClones()` versus `reportSuspiciousClones()`.
- Dependencies: `clang/Analysis/CloneDetection.h` provides `CloneDetector`, `StmtSequence`, `VariablePattern`, and clone constraints such as `RecursiveCloneTypeIIHashConstraint`, `OnlyLargestCloneConstraint`, `MatchingVariablePatternConstraint`.
- Integration role: `checkASTCodeBody()` feeds bodies into `Detector`; `checkEndOfTranslationUnit()` materializes clone groups once all bodies are seen, first for suspicious-clone analysis and optionally again for exact clone reporting.
- Risks: mutable checker state spans the whole translation unit, so correctness depends on the analyzer’s TU-level callback ordering. Suspicious-clone reporting only flags a single variable-pattern difference and intentionally ignores auto-suggestions due to accuracy concerns. File filtering is regex/pattern based, not semantic.
- Study notes: `makeLocation()` anchors reports to the start of `StmtSequence`; suspicious detection breaks after first qualifying pair per group, so it prefers signal over exhaustive reporting.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ContainerModeling.cpp`
- Purpose: modeling checker for STL/container-like mutation semantics, especially begin/end symbols and iterator invalidation/rebinding rules.
- Important symbols: `ContainerModeling` handles `check::PostCall`, `check::LiveSymbols`, `check::DeadSymbols`; call dispatch is split across `NoIterParamFunctions`, `OneIterParamFunctions`, `TwoIterParamFunctions`; helper APIs such as `createContainerBegin/End`, `invalidateIteratorPositions`, `reassignAllIteratorPositions`, `rebaseSymbolInIteratorPositionsIf`.
- Dependencies: tightly coupled to local `Iterator.h` state traits and helpers (`ContainerMap`, iterator position maps, `compare`, `assumeNoOverflow`, `setIteratorPosition`, `getContainerData`). Uses dynamic type info to classify container capabilities.
- Integration role: tracks symbolic begin/end offsets per container region, updates them on calls like `push_back`, `erase`, move assignment, and emits `NoteTag`s so downstream iterator bug reports can explain container mutations.
- Risks: classification heuristics are structural (`hasSubscriptOperator`, `push_front/pop_front`, `push_back/pop_back`) rather than container-type specific, so unusual container APIs may be mis-modeled. Many operations require existing symbolic begin/end data; otherwise modeling becomes partial. Move/erase logic depends on symbolic arithmetic and comparison simplification.
- Study notes: `shouldRegisterContainerModeling()` hard-requires C++ and analyzer option `aggressive-binary-operation-simplification=true`; the state printer is implemented for debug dumps; begin/end detection is name-based with `ends_with_insensitive("begin"/"end")`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ConversionChecker.cpp`
- Purpose: path-sensitive checker for lossy implicit conversions, focusing on sign loss and integer-to-smaller-integer / integer-to-float precision loss.
- Important symbols: single callback `check::PreStmt<ImplicitCastExpr>`; core helpers `isLossOfSign()`, `isLossOfPrecision()`, `reportBug()`.
- Dependencies: uses `ParentMap` to classify enclosing context, `CheckerContext::isNegative()` / `isGreaterOrEqual()` for symbolic range reasoning, and `llvm::APFloat` to derive exact integer precision of FP formats.
- Integration role: ignores explicit casts, macros, and casts-to-bool; treats assignments, compound assignments, comparisons, returns, and declarations differently to reduce noise.
- Risks: only checks implicit casts visible in the AST; macro-origin conversions are suppressed; negative-magnitude overflow into floating types is explicitly TODO; decisions rely on available path constraints, so unknown values produce fewer warnings.
- Study notes: precision logic computes a `RepresentsUntilExp` threshold for destination types and compares source range width against `1ULL << threshold`; evaluatable constant casts are treated as intentional and skipped.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DeadStoresChecker.cpp`
- Purpose: AST/CFG-based dead-store analysis using liveness, with special handling for dead initializations, nested assignments, and some defensive-programming patterns.
- Important symbols: `EHCodeVisitor` marks vars referenced in exception-handling code; `ReachableCode` filters unreachable CFG blocks; `DeadStoreObs` is a `LiveVariables::Observer` implementing the reporting logic; checker options are `ShowFixIts` and `WarnForDeadNestedAssignments`.
- Dependencies: `LiveVariables`, `ParentMap`, `Lexer` for fix-it source ranges, `DynamicRecursiveASTVisitor`, CFG traversal, and analyzer reporting APIs.
- Integration role: `checkASTCodeBody()` skips template instantiations, computes escaped locals (`FindEscaped` via address-taken or lambda ref-capture), then runs observer callbacks over all CFG blocks from `LiveVariables`.
- Risks: intentionally suppresses many cases: macros, references, nulling pointers, self-assignment, constant initializations, globals/consts/parameters in some init cases, EH-referenced variables, unreachable blocks, and DriverKit IIG-generated files. This reduces false positives but leaves blind spots.
- Study notes: `DeadInit`, `DeadIncrement`, `Enclosing`, and `Standard` produce different bug texts; fix-its only remove initializer syntax when the init has no side effects.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DebugCheckers.cpp`
- Purpose: collection of debug-only checkers that dump or visualize analyzer internals such as CFGs, dominators, liveness, call graphs, config, exploded graphs, and visited statements.
- Important symbols: one checker class per feature, e.g. `DominatorsTreeDumper`, `CFGViewer`, `CFGDumper`, `ConfigDumper`, `ExplodedGraphViewer`, `ReportStmts`.
- Dependencies: analyzer analyses (`Dominators`, `LiveVariables`, `CallGraph`), `ExprEngine`, `ExplodedGraph`, `Process::StandardErrHasColors`, and `AnalyzerOptions::ConfigTable`.
- Integration role: these are instrumentation frontends registered individually so users can opt into very targeted debug output without altering analyzer core.
- Risks: most dump to stderr or open graph viewers, so they are tooling/debug aids rather than stable diagnostics. `ReportStmts` intentionally emits a report on every visited statement and can flood output.
- Study notes: `LiveExpressionsDumper` uses `RelaxedLiveVariables`; `ConfigDumper` sorts config keys before printing; `CallGraphViewer/Dumper` operate at `TranslationUnitDecl` scope instead of per-body.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DebugContainerModeling.cpp`
- Purpose: debug helper exposing container-model state to analyzer test code through synthetic functions.
- Important symbols: `DebugContainerModeling` handles `eval::Call`; callback map supports `clang_analyzer_container_begin` and `clang_analyzer_container_end`; `analyzerContainerDataField()` binds the queried symbol or zero.
- Dependencies: local `Iterator.h` for `getContainerData()` / `ContainerData`; bug-report path only used for malformed calls (`Missing container argument`).
- Integration role: lets tests/assertion helpers inspect analyzer-maintained begin/end symbols by calling fake functions in analyzed code.
- Risks: only works when argument `SVal` resolves to a region with tracked container data; otherwise silently returns integer zero, which callers must interpret carefully.
- Study notes: interestingness propagation note tag marks the container interesting when the field symbol becomes interesting in a bug report.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DebugIteratorModeling.cpp`
- Purpose: debug helper exposing iterator-model state via synthetic analyzer functions.
- Important symbols: callback map for `clang_analyzer_iterator_position`, `clang_analyzer_iterator_container`, `clang_analyzer_iterator_validity`; templated `analyzerIteratorDataField()` centralizes binding logic.
- Dependencies: local `Iterator.h` for `getIteratorPosition()` and `IteratorPosition` accessors; uses symbolic/nonloc/loc defaults for absent tracking.
- Integration role: supports analyzer regression tests and manual inspection of iterator state without affecting normal diagnostics.
- Risks: missing iterator metadata collapses to default zero/null/invalid values, so absence of tracking is indistinguishable from some concrete results unless the test is written carefully.
- Study notes: unlike container debug checker, it does not propagate interestingness; all supported hooks are simple `eval::Call` models.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DereferenceChecker.cpp`
- Purpose: builtin null/undefined/fixed-address dereference checker plus a sibling null-pointer-arithmetic checker.
- Important symbols: `DerefBugType` customizes array/field phrasing; `DereferenceChecker` is a `CheckerFamily` over `check::Location`, `check::Bind`, `check::PreStmt<BinaryOperator>`, and `ImplicitNullDerefEvent` dispatch; frontends are `NullDerefChecker`, `FixedDerefChecker`, `NullPointerArithmChecker`.
- Dependencies: core symbolic execution (`assume`, `generateSink/ErrorNode`), bugreporter utilities (`trackExpressionValue`, `getDerefExpr`), target info for x86 address-space suppression, and `CheckerHelpers::parseAssignment`.
- Integration role: `checkLocation()` diagnoses direct loads/stores through null/undef/fixed addresses; `checkBind()` handles reference binding and label addresses; `checkPreStmt()` warns on arithmetic like `NULL + x` or `p - NULL`; implicit-null cases are surfaced as events for other checkers.
- Risks: suppression rules are architecture/address-space aware and can hide reports; constant-address deref is treated specially and may be valid in niche code if that checker is disabled; reference initialization intentionally does not constrain nullness afterward to match runtime behavior, which is subtle but important.
- Study notes: report text is specialized for array subscripts, member access, ivar access, and unary deref; `AddDerefSource()` enriches diagnostics with variable/field provenance.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DirectIvarAssignment.cpp`
- Purpose: Objective-C checker that warns when code writes directly to an ivar backing a property instead of using the setter.
- Important symbols: `DefaultMethodFilter` exempts init/dealloc/copy families and selector names containing `init`/`Init`; `DirectIvarAssignment::MethodCrawler` scans method bodies for assignment operators targeting `ObjCIvarRefExpr`; `AttrFilter` optionally narrows checking to annotated methods.
- Dependencies: ObjC AST (`ObjCImplementationDecl`, `ObjCPropertyDecl`, `ObjCIvarDecl`, method families, synthesized accessors), `AnnotateAttr`, `StmtVisitor`, `BugReporter`.
- Integration role: builds an ivar-to-property map per implementation via `findPropertyBackingIvar()`, then inspects each instance method body except synthesized accessors and filtered methods.
- Risks: only direct assignment operators are checked; other mutating patterns are invisible. Backing ivar discovery uses synthesized/default ivar naming heuristics. False-positive suppression relies on string-valued annotations.
- Study notes: checker option `AnnotatedFunctions` swaps the filter to only analyze methods annotated with `objc_no_direct_instance_variable_assignment`; assignments inside getter/setter implementations for the same property are exempted.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DivZeroChecker.cpp`
- Purpose: detects definite division/remainder by zero and a taint-specialized “possibly zero” variant.
- Important symbols: `DivZeroChecker` is a `CheckerFamily<check::PreStmt<BinaryOperator>>`; frontends are `DivideZeroChecker` and `TaintedDivChecker`; helpers `reportBug()` and `reportTaintBug()` build differentiated reports.
- Dependencies: `ConstraintManager::assumeDual()` for zero/nonzero splitting, taint API `getTaintedSymbols()`, bugreporter value tracking, and common bug categories.
- Integration role: handles `/`, `%`, `/=`, `%=` on scalar RHS. Definite zero emits a normal error; symbolic maybe-zero with tainted denominator emits a taint-category warning but continues analysis on the nonzero state.
- Risks: undefined denominator values are intentionally delegated elsewhere; only tainted maybe-zero gets a warning, so untainted uncertain-zero paths are silently pruned to nonzero for progress.
- Study notes: `getDenomExpr()` pulls the RHS expression from the `PreStmt` node for value tracking; the two user-facing checkers share one backend.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypeChecker.cpp`
- Purpose: observer checker that reports mismatches between tracked dynamic type and static cast target type, mainly for Objective-C object pointers.
- Important symbols: `DynamicTypeChecker` uses `check::PostStmt<ImplicitCastExpr>`; `DynamicTypeBugVisitor` explains where the tracked type was inferred; `reportTypeError()` formats the mismatch diagnostic.
- Dependencies: depends on `DynamicTypeInfo` produced elsewhere, `BugReporterVisitor`, and ObjC subtype checks through `ASTContext::canAssignObjCInterfaces`.
- Integration role: only handles `CK_BitCast` implicit casts, strips `kindof`, ignores specialized ObjC generics to avoid duplicate reports with the generics checker, and accepts cases where the tracked type may be a subclass.
- Risks: C++ support is explicitly TODO; only works when regions have valid tracked dynamic types; skips interfaces without definitions, which avoids noise but hides some mismatches.
- Study notes: diagnostic visitor compares state vs predecessor to emit a note only when tracked type changes; bug report marks the region interesting and highlights the cast source range.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypePropagation.cpp`
- Purpose: mixed modeling/reporting backend that propagates dynamic type information for C++/ObjC flows and also powers ObjC generics checking.
- Important symbols: `REGISTER_MAP_WITH_PROGRAMSTATE(MostSpecializedTypeArgsMap, SymbolRef, const ObjCObjectPointerType *)`; checker family hooks include calls, casts, `CXXNewExpr`, dead-symbol cleanup, and ObjC message pre/post hooks; frontend `ObjCGenericsChecker` is optional while backend registration can happen independently.
- Dependencies: heavy use of dynamic type APIs (`setDynamicTypeInfo`, `getClassObjectDynamicTypeInfo`, `removeDeadTypes`), ObjC substitution APIs (`substObjCTypeArgs`, `getObjCSubstitutions`), parent maps, and call-event subclasses.
- Integration role: records fixed dynamic type during base ctors/dtors, infers return types for `alloc/new/init`, propagates more precise ObjC types across implicit casts, tracks specialized generic args in `MostSpecializedTypeArgsMap`, validates generic method arguments/returns, and reports incompatible conversions with `GenericsBugVisitor`.
- Risks: logic is specialized and assumption-heavy. Comments explicitly note incomplete case handling in `storeWhenMoreInformative()`, duplicated information between dynamic-type maps, and intentional suppression on explicit casts. Many paths only apply to ObjC `CK_BitCast` conversions or invariant type parameters.
- Study notes: `inferReceiverType()` is central for class-object and related-result reasoning; `findMethodDecl()` effectively “devirtualizes” ObjC lookup toward the tracked type; `registerDynamicTypePropagation()` exists so other checkers can rely on the backend without enabling the generics frontend.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/EnumCastOutOfRangeChecker.cpp`
- Purpose: warns when an integer-to-enum cast can be proven not to match any enumerator value of the destination enum.
- Important symbols: `ConstraintBasedEQEvaluator` asks the constraint manager whether the cast operand could equal a specific enumerator; `getDeclValuesForEnum()` gathers enumerator constants; `EnumCastOutOfRangeChecker::reportWarning()` formats the diagnostic.
- Dependencies: `check::PreStmt<CastExpr>`, symbolic values/constraint solving, `FlagEnumAttr`, and `llvm::formatv`.
- Integration role: currently only handles `CK_IntegralCast`, skips non-enum targets and `[[clang::flag_enum]]` enums, and treats the cast as safe if any enumerator remains possible under current constraints.
- Risks: compares only against declared enumerator values, not the full standard-defined enum value range, so it is intentionally conservative but may still miss intended flag-like enums without `flag_enum`. Empty enums are skipped to avoid false positives like `std::byte`.
- Study notes: report includes the concrete value when available and adds a note pointing to the enum declaration; if the cast operand is not a `DefinedOrUnknownSVal`, analysis bails out early.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoChecker.cpp`
- Purpose: validates usage protocol for `errno`, especially reads when the value may be undefined and overwrites/calls before a required check occurs.
- Important symbols: checker hooks are `check::Location`, `check::PreCall`, `check::RegionChanges`; option `AllowErrnoReadOutsideConditions`; bug types `BT_InvalidErrnoRead` and `BT_ErrnoNotChecked`.
- Dependencies: local `ErrnoModeling.h` provides `getErrnoLoc()`, `getErrnoState()`, `setErrnoState()`, `clearErrnoState()`, and state enum values like `MustBeChecked`, `MustNotBeChecked`, `Irrelevant`. Also uses `ParentMapContext` to detect condition expressions.
- Integration role: on loads/stores of the modeled errno location, it enforces state transitions and diagnostics; before extern C global system-header calls, it warns if errno should have been checked first; on region invalidation, it clears errno state when the tracked region or its memory space is invalidated.
- Risks: protocol accuracy depends on `ErrnoModeling` and on heuristics that treat almost any system function as potentially changing `errno`. Condition detection walks only the first parent chain and intentionally stops at `CallExpr`, so odd AST shapes may escape the heuristic.
- Study notes: if `AllowErrnoReadOutsideConditions` is true, undefined-read warnings are limited to condition contexts; “not checked” bugs can be attributed either to a direct overwrite or to a specific upcoming function call.
