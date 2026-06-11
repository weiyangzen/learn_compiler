## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersInternal.h`
- Purpose: core internal substrate for Clang AST matchers. It defines matcher type erasure (`DynTypedMatcher`), typed wrappers (`Matcher<T>`, `BindableMatcher<T>`), traversal hooks (`ASTMatchFinder`), binding storage (`BoundNodesMap`, `BoundNodesTreeBuilder`), and a large set of reusable matcher adapters/helpers.
- Important symbols:
  - Metaprogramming/type plumbing: `TypeList`, `TypeListContainsSuperOf`, `ExtractFunctionArgMeta`, `GetClade`, `new_from_tuple`.
  - Matcher runtime: `DynMatcherInterface`, `MatcherInterface<T>`, `SingleNodeMatcherInterface<T>`, `DynTypedMatcher`, `Matcher<T>`, `TrueMatcher`.
  - Traversal/composition: `makeAllOfComposite`, `Variadic(AllOf|DynCastAllOf)Matcher`, `VariadicOperatorMatcher`, `ArgumentAdaptingMatcherFunc`, `TraversalMatcher`, `TraversalWrapper`.
  - Binding/result transport: `BoundNodesMap`, `BoundNodesTreeBuilder`, `NotEqualsBoundNodePredicate`.
  - Concrete internal matchers/helpers: `HasNameMatcher`, `HasDeclarationMatcher`, `HasOverloadedOperatorNameMatcher`, `HasAnyOperatorNameMatcher`, `Has/ForEach/HasDescendant/HasParent/HasAncestor` matchers, `ValueEqualsMatcher`, `LocMatcher`, `TypeTraverseMatcher`, `TypeLocTraverseMatcher`.
- Dependencies: heavy dependence on Clang AST node APIs (`Decl`, `Stmt`, `Type`, `TypeLoc`, `NestedNameSpecifier`, Objective-C nodes, templates) plus LLVM support types (`ArrayRef`, `SmallVector`, `Regex`, `ManagedStatic`, intrusive refcounting). It also expects dynamic node support from `ASTTypeTraits`.
- Integration role: this is the internal contract used by public matcher definitions in `ASTMatchers.h` and by macro-generated matchers in `ASTMatchersMacros.h`. Dynamic parser/registry layers also rely on `DynTypedMatcher` and matcher conversion rules defined here.
- Risks / subtle points:
  - `DynTypedMatcher::getID()` uses `reinterpret_cast<uint64_t>(Implementation.get())`; identity depends on object address stability and documented assumptions about not allocating replacement implementations during matching.
  - Many conversions are intentionally permissive/contravariant; incorrect `ASTNodeKind` restrictions can produce matchers that compile but never match.
  - `BoundNodesMap::isComparable()` gates memoization/comparison on node memoization data; not all `DynTypedNode`s support that.
  - Operator-equivalence helpers map overloaded operators into builtin operator enums; correctness depends on arity and `DirectCallee` parameter count for pre/post inc/dec.
- Study notes: read this in layers: `MatcherInterface<T>` -> `DynTypedMatcher` -> `Matcher<T>` conversions -> traversal via `ASTMatchFinder` -> adapter/polymorphic helpers. The dense middle section is mostly matcher-construction machinery, not policy.

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersMacros.h`
- Purpose: macro DSL for defining matcher factories and their backing matcher classes in one place, minimizing boilerplate for AST matcher authors.
- Important symbols/macros:
  - Simple factories: `AST_MATCHER_FUNCTION`, `AST_MATCHER_FUNCTION_P`.
  - Typed matchers: `AST_MATCHER`, `AST_MATCHER_P`, `AST_MATCHER_P2`.
  - Polymorphic matchers: `AST_POLYMORPHIC_SUPPORTED_TYPES`, `AST_POLYMORPHIC_MATCHER`, `AST_POLYMORPHIC_MATCHER_P`, `AST_POLYMORPHIC_MATCHER_P2`.
  - Type traversal matchers: `AST_TYPE_TRAVERSE_MATCHER(_DECL/_DEF)`, `AST_TYPELOC_TRAVERSE_MATCHER(_DECL/_DEF)`.
  - Regex-based matchers: `AST_MATCHER_REGEX`, `AST_POLYMORPHIC_MATCHER_REGEX`.
- Dependencies: built directly on internal machinery from `ASTMatchersInternal.h`; uses `CLANG_ABI` for extern matcher declarations and `llvm::Regex`.
- Integration role: public matcher headers/macros expand into `internal::matcher_*` classes implementing `MatcherInterface` and return typed or polymorphic matcher objects. This is the authoring surface for most hand-written matchers in Clang.
- Risks / subtle points:
  - Macro expansion places implementation classes in `internal`; ODR issues are possible if users define same matcher names across TUs without namespace isolation.
  - Overload forms synthesize typedefs like `DefineMatcher_Type0`; these are part of overload-resolution scaffolding and are easy to break with signature changes.
  - Type traversal macros depend on exact member function names (`FunctionName`, `FunctionNameLoc`, `FunctionNameType` patterns).
- Study notes: useful to pair with `ASTMatchersInternal.h`; every macro maps almost mechanically to `MatcherInterface` subclasses plus a convenience constructor.

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Diagnostics.h`
- Purpose: error accumulation and formatting for dynamic matcher parsing/registry failures.
- Important symbols:
  - Source model: `SourceLocation`, `SourceRange`, `ParserValue`.
  - `Diagnostics::ErrorType` covers registry and parser failures; parser codes start at `100`, registry codes at `1`.
  - `Diagnostics::Context` and `OverloadContext` are RAII scopes that capture matcher-construction stack frames and overload-candidate grouping.
  - `ArgStream` is a lightweight streaming adapter to collect message arguments.
- Dependencies: `VariantValue`, LLVM `Twine`, `raw_ostream`, `ArrayRef`.
- Integration role: parser and registry paths append structured errors with contextual stacks, then render either flat or full-context diagnostic strings.
- Risks / subtle points:
  - Diagnostics are stack-sensitive: missing RAII scope usage would silently lose context.
  - `OverloadContext::revertErrors()` suggests speculative parsing/build attempts; callers must be disciplined about when to merge vs discard overload failures.
- Study notes: the type is intentionally data-oriented: `ErrorContent` stores a context stack plus one or more `Message`s, which is important for ambiguous-overload reporting.

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Parser.h`
- Purpose: declarative-expression parser for textual matcher syntax like `matcher(arg).bind("id")`, with optional completion support.
- Important symbols:
  - `Parser::Sema`: abstraction layer for matcher lookup/build semantics.
  - `RegistrySema`: default implementation backed by the dynamic registry.
  - Entry points: `parseMatcherExpression`, `parseExpression`, `completeExpression`.
  - Internal parser flow methods: `parseBindID`, `parseExpressionImpl`, `parseMatcherBuilder`, `parseMatcherExpressionImpl`, `parseIdentifierPrefixImpl`.
- Dependencies: `ASTMatchersInternal.h`, dynamic `Registry`, `VariantValue`, `Diagnostics`, `StringMap`.
- Integration role: converts source text into `VariantValue` / `DynTypedMatcher`, deferring semantic construction to `Sema`. This decouples syntax from matcher registry policy and also supports editor completion.
- Risks / subtle points:
  - Public API mutates `StringRef &Code` / `MatcherCode`, so callers must expect consumption/advancement semantics.
  - Completion depends on context stack entries of `(MatcherCtor, arg index)`; incorrect maintenance would degrade completion quality rather than hard-fail.
  - `isBuilderMatcher` and `buildMatcherCtor` indicate a two-phase path for builder matchers, which is easy to overlook when tracing parse behavior.
- Study notes: the class is mostly interface in this header; the key architectural fact is that parsing does not directly know matcher semantics beyond what `Sema` exposes.

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Registry.h`
- Purpose: central dynamic matcher registry interface, allowing construction, lookup, completion, and binding of matchers by name.
- Important symbols:
  - `MatcherDescriptorPtr`: owning wrapper around forward-declared `MatcherDescriptor`; custom because `unique_ptr` cannot destroy incomplete type here.
  - `MatcherCtor`: opaque handle (`const MatcherDescriptor *`).
  - `MatcherCompletion`: completion item with `TypedText`, declaration text, and `Specificity`.
  - `Registry` static APIs: `lookupMatcherCtor`, `constructMatcher`, `constructBoundMatcher`, `buildMatcherCtor`, completion helpers, `nodeMatcherType`, `isBuilderMatcher`.
- Dependencies: `Diagnostics`, `VariantValue`, LLVM `ArrayRef`/`StringRef`.
- Integration role: `Parser::RegistrySema` delegates almost entirely here. This is the name-to-constructor bridge for runtime matcher creation.
- Risks / subtle points:
  - `Specificity == 0` is documented as trivial always/never matcher and should be excluded from completions; completion consumers must honor that contract.
  - Binding is a second step via `constructBoundMatcher`; non-bindable matchers fail dynamically rather than at C++ compile time.
- Study notes: because descriptors are opaque in this header, the key thing to understand is the API shape and ownership model, not implementation details.

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/VariantValue.h`
- Purpose: runtime type-erased value system for dynamic matcher construction, supporting literals, node kinds, and polymorphic or typed matchers.
- Important symbols:
  - `ArgKind`: dynamic type descriptor for matcher args/results (`AK_Matcher`, `AK_Node`, scalar kinds).
  - `VariantMatcher`: wrapper over single, polymorphic, or variadic-operator matchers; supports convertibility queries and typed extraction.
  - `VariantValue`: tagged union holding bool/double/unsigned/string/node kind/matcher.
- Dependencies: public `ASTMatchers.h`, internal matcher types, LLVM intrusive refcounting and standard smart pointers.
- Integration role: parser produces `VariantValue`s, registry consumes them, and `VariantMatcher` resolves overload ambiguity and target-node conversion.
- Risks / subtle points:
  - `VariantMatcher::hasTypedMatcher` requires unique convertibility; multiple viable overloads count as ambiguous and return false.
  - `VariantValue` manually manages heap-allocated members inside a raw union; copy/assignment/destruction correctness is critical.
  - `ArgKind::isConvertibleTo` specificity scoring drives both overload resolution and code completion ranking.
- Study notes: conceptually split this into “value typing” (`ArgKind`, `VariantValue`) and “matcher typing” (`VariantMatcher` plus `MatcherOps`).

## `sources/llvm-project/clang/include/clang/ASTMatchers/LowLevelHelpers.h`
- Purpose: exposes a small matcher-adjacent helper API that works directly on AST nodes without requiring the matcher framework.
- Important symbols:
  - Two overloads of `matchEachArgumentWithParamType` for `CallExpr` and `CXXConstructExpr`.
  - Callback shape: `function_ref<void(QualType /*Param*/, const Expr * /*Arg*/)>`.
- Dependencies: `Expr`, `ExprCXX`, `Type`, LLVM `function_ref`.
- Integration role: reusable low-level utility for clients that need argument/parameter pairing but either cannot or should not use full AST matchers for performance reasons.
- Risks / subtle points:
  - Interface reveals no fallback behavior for mismatched arg/param counts or variadics; users need implementation knowledge from `.cpp` before relying on edge-case semantics.
- Study notes: tiny header, but relevant because it signals matcher logic has been factored for reuse in analysis/perf-sensitive code.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/CFGReachabilityAnalysis.h`
- Purpose: lazy reverse reachability analysis for Clang CFG blocks.
- Important symbols:
  - `CFGReverseBlockReachabilityAnalysis`.
  - Internal caches: `ReachableSet` (`BitVector`), `ReachableMap` keyed by destination block ID, plus `analyzed` bitmap.
  - API: constructor from `CFG`, `isReachable(Src, Dst)`, private `mapReachability(Dst)`.
- Dependencies: LLVM `BitVector`, `DenseMap`; forward declarations of `CFG` and `CFGBlock`.
- Integration role: reusable query engine for analyses/checkers that repeatedly ask whether many sources can reach a common destination.
- Risks / subtle points:
  - The design is destination-centric; performance is good for repeated same-destination queries but not obviously for uniformly random pairs.
  - Block IDs are used as stable indices; correctness assumes CFG block numbering is dense and stable over analysis lifetime.
- Study notes: this is intentionally “mostly path-insensitive”; callers should not mistake reachability for condition-sensitive executability.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/CalledOnceCheck.h`
- Purpose: interface for analysis enforcing that function-like parameters are invoked exactly once.
- Important symbols:
  - `NeverCalledReason` enum class classifies missing-call paths.
  - `CalledOnceCheckHandler` callback interface for reporting double-calls, never-called cases, capture-related cases, and block guarantees.
  - `checkCalledOnceParameters(AnalysisDeclContext&, CalledOnceCheckHandler&, bool CheckConventionalParameters)`.
- Dependencies: forward declarations only (`AnalysisDeclContext`, CFG-related AST nodes).
- Integration role: checker front-end API; concrete consumers implement `CalledOnceCheckHandler` to translate findings into diagnostics or other reporting.
- Risks / subtle points:
  - Several callbacks are no-op default implementations, so forgetting to override yields silent suppression.
  - The API distinguishes “called directly” vs “used otherwise” and “completion handler” vs ordinary parameter; those dimensions matter for diagnostics policy.
- Study notes: the header is diagnostic-contract heavy. The analysis algorithm is elsewhere; here the important thing is what evidence it can emit.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/Consumed.h`
- Purpose: intra-procedural typestate/consumed-state analysis for uniqueness/linear-style ownership properties.
- Important symbols:
  - State model: `ConsumedState` (`CS_None`, `CS_Unknown`, `CS_Unconsumed`, `CS_Consumed`).
  - Reporting API: `ConsumedWarningsHandlerBase`.
  - Dataflow state: `ConsumedStateMap` tracking states for `VarDecl` and `CXXBindTemporaryExpr`, reachability, and branch source.
  - CFG bookkeeping: `ConsumedBlockInfo`.
  - Driver: `ConsumedAnalyzer::run`, with `ExpectedReturnState`.
- Dependencies: CFG infrastructure, diagnostics types, LLVM containers, `PostOrderCFGView`.
- Integration role: a custom dataflow framework layered over Clang CFG; warnings handler decouples the analysis from front-end diagnostics.
- Risks / subtle points:
  - `ConsumedStateMap` copy assignment is deleted, implying move/ownership patterns matter in implementation.
  - Loop handling is specialized (`intersectAtLoopHead`, mismatch warning), so loop joins are semantically important and potentially a source of false positives/negatives.
  - Reachability is embedded in the state map, meaning transfer and merge logic must account for unreachable blocks explicitly.
- Study notes: understand this as a classic forward typestate analysis with custom loop/backedge bookkeeping rather than generic dataflow framework usage.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/Dominators.h`
- Purpose: Clang CFG dominator/post-dominator trees plus control-dependency computation using LLVM generic dominance infrastructure.
- Important symbols:
  - Template `CFGDominatorTreeImpl<IsPostDom>`, aliases `CFGDomTree` and `CFGPostDomTree`.
  - Main APIs: `buildDominatorTree`, `dominates`, `properlyDominates`, `findNearestCommonDominator`, `changeImmediateDominator`, `isReachableFromEntry`, `dump`, `print`.
  - `ControlDependencyCalculator` built on post-dominance and `IDFCalculatorBase`.
  - LLVM specializations: `IDFCalculatorDetail::ChildrenGetterTy<clang::CFGBlock, IsPostDom>`, `GraphTraits` for `DomTreeNode*` and `CFGDomTree*`.
- Dependencies: `AnalysisDeclContext`, `CFG`, LLVM dominance, graph, and frontier utilities.
- Integration role: analysis service object (`ManagedAnalysis`) for clients needing dominance or control-dependence over Clang CFGs.
- Risks / subtle points:
  - Header documents LLVM domtree virtual-root null semantics explicitly; code assumes null CFG pointers in traversal mean virtual roots and filters them in IDF children getter.
  - `compare()` returns `true` on mismatch, not equality; easy to misread.
  - `cfg` is a raw pointer set by `buildDominatorTree`; users must not call CFG-dependent methods before initialization.
- Study notes: this is mostly thin adaptation of LLVM domtree infrastructure to Clang CFG types; the interesting custom piece is control-dependence via post-dominance frontier.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ExprMutationAnalyzer.h`
- Purpose: query whether an expression, declaration, or pointee is mutated within a statement subtree, with memoization and function-parameter support.
- Important symbols:
  - `ExprMutationAnalyzer::Memoized` caches expression results, pointee results, and per-function parameter analyzers.
  - `Analyzer` inner class exposes `findMutation` / `findPointeeMutation` for `Expr` and `Decl`.
  - Numerous specialized finders: direct/member/array/cast/range-loop/reference/function-arg mutation, plus pointee mutation variants.
  - `FunctionParmMutationAnalyzer` memoizes mutation queries for `ParmVarDecl` over a function body.
- Dependencies: AST matchers, `ASTContext`, LLVM dense maps, `unique_ptr`.
- Integration role: higher-level analyses can cheaply ask “is this mutated?” without manually writing AST traversals; likely reused by diagnostics/refactoring logic.
- Risks / subtle points:
  - Memoization is scoped to a statement/context and shared into parameter analyzers; stale caches would be dangerous if reused across AST changes.
  - Uses AST matchers internally (`BoundNodes`-based helpers), so behavior depends on matcher selection and may miss non-patterned mutations.
  - Unevaluated statements are explicitly ignored via `isUnevaluated`.
- Study notes: the header reveals the mutation taxonomy; to understand behavior, trace finder ordering and memoization maps first.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/IntervalPartition.h`
- Purpose: partitions a CFG into intervals and derives a weak topological ordering (WTO) for reducible graphs.
- Important symbols:
  - Public API: `WeakTopologicalOrdering`, `getIntervalWTO`, `WTOCompare`.
  - Internal graph model: `CFGIntervalNode`, `CFGIntervalGraph`.
  - Internal algorithms: `buildInterval`, `partitionIntoIntervals(const CFG&)`, `partitionIntoIntervals(const CFGIntervalGraph&)`.
- Dependencies: `CFG`, LLVM `DenseSet`, STL deque/vector/memory.
- Integration role: provides a loop-aware ordering useful for fixpoint/dataflow iteration strategies, especially with widening.
- Risks / subtle points:
  - WTO is only returned for reducible CFGs; callers must handle `nullopt`.
  - This implementation intentionally drops explicit nesting structure and keeps only ordering, which may limit clients needing hierarchical loop structure.
  - `WTOCompare` uses precomputed `BlockOrder` indexed by block ID; out-of-range defaults to zero.
- Study notes: the header has unusually strong algorithmic documentation; it is worth reading before code because it states the exact theoretical basis and limitations.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Checker.h`
- Purpose: final enforcement stage for the lifetime-safety pipeline, detecting use-after-free by combining prior analyses.
- Important symbols:
  - Single entry point: `runLifetimeChecker(const LoanPropagationAnalysis&, const MovedLoansAnalysis&, const LiveOriginsAnalysis&, FactManager&, AnalysisDeclContext&, LifetimeSafetySemaHelper*)`.
- Dependencies: internal lifetime analysis products (`Facts`, `LiveOrigins`, `LoanPropagation`) plus public `LifetimeSafety.h`.
- Integration role: checker sits after fact generation and dataflow analyses; it consumes propagated loans, moved-loan info, and liveness to emit diagnostics through `LifetimeSafetySemaHelper`.
- Risks / subtle points:
  - The interface strongly couples checker correctness to consistency of all prior analyses’ `ProgramPoint`/origin/loan semantics.
- Study notes: minimal header, but important architectural marker: policy enforcement is separated from dataflow computation.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Facts.h`
- Purpose: defines the event vocabulary (“facts”) used by the lifetime-safety analysis and the manager storing them per CFG block.
- Important symbols:
  - Base class `Fact` with `Kind` enum: `Issue`, `Expire`, `OriginFlow`, `Use`, `MovedOrigin`, `TestPoint`, `OriginEscapes`, `InvalidateOrigin`, `KillOrigin`.
  - Concrete fact types: `IssueFact`, `ExpireFact`, `OriginFlowFact`, `ReturnEscapeFact`, `FieldEscapeFact`, `GlobalEscapeFact`, `UseFact`, `InvalidateOriginFact`, `MovedOriginFact`, `TestPointFact`, `KillOriginFact`.
  - `ProgramPoint = const Fact *` with “after” semantics.
  - `FactManager`: owns facts in a bump allocator, assigns `FactID`, stores per-block fact lists, exposes managers for loans/origins.
- Dependencies: AST decl/expression nodes, `Loans`, `Origins`, `Utils`, CFG, `AnalysisDeclContext`, LLVM containers/debug.
- Integration role: facts are the IR bridging AST/CFG event extraction (`FactsGenerator`) and later dataflow analyses (`LoanPropagation`, `LiveOrigins`, `MovedLoans`, checker).
- Risks / subtle points:
  - `ProgramPoint` identity is pointer-based to allocated `Fact` objects; fact lifetime must outlive all analyses.
  - Ordering within a block matters because program points are “after fact”; `FactManager::addBlockFacts` preserves provided sequence.
  - `UseFact` distinguishes read vs write with `markAsWritten`; misuse would directly affect false positives for use-after-free.
- Study notes: the most important conceptual split is between storage events (`Issue`, `Expire`, `Invalidate`, `Kill`) and propagation/use events (`OriginFlow`, `Use`, `MovedOrigin`, escapes).

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/FactsGenerator.h`
- Purpose: traverses AST/CFG elements to generate lifetime facts for each CFG block.
- Important symbols:
  - Visitor entrypoints for many AST nodes: `VisitDeclStmt`, `VisitDeclRefExpr`, `VisitCallExpr`, `VisitReturnStmt`, `VisitBinaryOperator`, `VisitCXXDeleteExpr`, etc.
  - Transfer helpers: `flow`, `flowOrigin`, `killAndFlowOrigin`, `handleAssignment`, `handleFunctionCall`, `handleInvalidatingCall`, `handleDestructiveCall`, `handleMovedArgsInCall`.
  - Cleanup/CFG lifecycle helpers: `handleLifetimeEnds`, `handleFullExprCleanup`, `handleExitBlock`.
  - Test support: `handleTestPoint`.
  - `UseFacts` map tracks `UseFact*` per expression so writes can retroactively reclassify reads.
- Dependencies: `StmtVisitor`, lifetime fact/origin infrastructure, `AnalysisDeclContext`, CFG, LLVM small vectors.
- Integration role: front end of lifetime analysis pipeline. It converts AST semantics into a per-block sequence of facts later consumed by dataflow analyses.
- Risks / subtle points:
  - Correct block-local fact ordering is critical, especially for `EscapesInCurrentBlock` being appended after expiration facts.
  - Alias between AST expressions and use facts is used to convert reads into writes; incorrect expression identity matching would misclassify uses.
  - Many helper paths depend on lifetime-annotation heuristics (`GSL`, invalidation methods, moved args), so policy drift here affects the whole analysis.
- Study notes: this is where most semantic modeling lives. Follow `handleAssignment`, `handleFunctionCall`, and cleanup handlers first; they likely explain most generated fact patterns.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h`
- Purpose: helper predicates for explicit and inferred lifetime annotations, especially for STL/GSL-like pointer semantics.
- Important symbols:
  - Namespace-scoped helpers such as `isInStlNamespace`, `isPointerLikeType`, `isGslPointerType`, `isGslOwnerType`.
  - Redeclaration-aware attribute lookup: `getDeclWithMergedLifetimeBoundAttrs` overloads, `getDirectImplicitObjectLifetimeBoundAttr`, `getImplicitObjectParamLifetimeBoundAttr`.
  - Policy predicates: `isNormalAssignmentOperator`, `isAssignmentOperatorLifetimeBound`, `implicitObjectParamIsLifetimeBound`, `shouldTrackImplicitObjectArg`, `shouldTrackFirstArgument`, `shouldTrackSecondArgument`, `isUniquePtrRelease`, `isInvalidationMethod`, `destructsFirstArg`, `isStdCallableWrapperType`.
- Dependencies: `Attr.h`, `DeclCXX.h`.
- Integration role: central policy layer shared by fact generation and lifetime-safety inference, especially for standard-library behavior that is not represented directly in core AST types.
- Risks / subtle points:
  - Some helpers encode library-specific conventions rather than purely attribute-driven behavior, so they are a likely source of portability/version-sensitivity.
  - Redeclaration-merging helpers show that annotation visibility across declarations is important; using the wrong declaration would miss attributes.
- Study notes: this is effectively the rules table for what the lifetime analysis considers borrow-propagating, invalidating, or lifetimebound.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeSafety.h`
- Purpose: top-level API and orchestration layer for the lifetime-safety analysis pipeline.
- Important symbols:
  - Config/state: `LifetimeSafetyOpts`, `WarningScope`.
  - Diagnostic bridge: abstract `LifetimeSafetySemaHelper` with reporting/suggestion hooks for use-after-scope/return, invalidation, `noescape`, `lifetimebound`, and inferred annotations.
  - Main entry: `runLifetimeSafetyAnalysis`.
  - Internal orchestrator: `LifetimeFactory` for immutable collection factories and `LifetimeSafetyAnalysis` which owns `FactManager`, `LiveOrigins`, `LoanPropagation`, `MovedLoans`.
- Dependencies: AST decls, all internal lifetime analysis headers, `AnalysisDeclContext`, LLVM `PointerUnion`.
- Integration role: bridges analysis and Sema without introducing a library cycle; packages the multi-stage analysis into one callable entry point.
- Risks / subtle points:
  - The large `LifetimeSafetySemaHelper` interface is default-noop; missing overrides silently suppress diagnostics and inferred-attribute actions.
  - `LifetimeFactory` centralizes immutable-collection factories so all states share allocators/canonicalization policy; mixing factories would break structural sharing assumptions.
- Study notes: architecturally important because it explains the dependency boundary: analysis code cannot depend directly on `clangSema`, so reporting is inverted through this interface.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeStats.h`
- Purpose: accumulates and prints statistics for missing-origin coverage in lifetime analysis.
- Important symbols:
  - `LifetimeSafetyStats` with `ExprStmtClassToMissingOriginCount` and `ExprTypeToMissingOriginCount`.
  - `printStats(const LifetimeSafetyStats&)`.
- Dependencies: `TypeBase.h`, LLVM `DenseMap` and `StringMap`.
- Integration role: optional observability side-channel for analysis quality/coverage, not part of the core checking algorithm.
- Risks / subtle points:
  - Stats are keyed by raw `Type*` and statement-class names, so interpretation depends on stable AST type identities and frontend printing logic elsewhere.
- Study notes: small file, but it signals the project is tracking “where origins are missing,” which is useful when analyzing false negatives.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LiveOrigins.h`
- Purpose: backward dataflow analysis computing which origins are live at each program point and why.
- Important symbols:
  - `CausingFactType` = `PointerUnion<const UseFact*, const OriginEscapesFact*>`.
  - `LivenessKind` (`Dead`, `Maybe`, `Must`) and `LivenessInfo` storing cause + certainty.
  - `LivenessMap = ImmutableMap<OriginID, LivenessInfo>`.
  - `LiveOriginsAnalysis` with `getLiveOriginsAt(ProgramPoint)` and `dump(...)`.
- Dependencies: `Facts`, `Origins`, CFG, `AnalysisDeclContext`, LLVM immutable maps/folding sets/debug.
- Integration role: provides the “is any future use/escape still interested in this origin?” signal required to decide whether an expired loan actually matters.
- Risks / subtle points:
  - `Maybe` vs `Must` encodes path sensitivity into diagnostic confidence; later consumers must preserve that distinction.
  - Causes collapse to the earliest use when multiple paths contribute, so precision is intentionally lossy for diagnostics.
- Study notes: this is the backward half of the pipeline; read alongside `LoanPropagation` to see how liveness and loan possession are intersected.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LoanPropagation.h`
- Purpose: forward dataflow analysis mapping each origin to the set of loans it currently holds.
- Important symbols:
  - State types: `LoanSet = ImmutableSet<LoanID>`, `OriginLoanMap = ImmutableMap<OriginID, LoanSet>`.
  - `LoanPropagationAnalysis` API: constructor, `getLoans(OriginID, ProgramPoint)`, `buildOriginFlowChain(...)`.
- Dependencies: `Facts`, CFG, `AnalysisDeclContext`, LLVM immutable collections.
- Integration role: computes the main borrow-state lattice consumed by checker and moved-loan analysis.
- Risks / subtle points:
  - Comments note immutable-set performance tradeoffs and possible bitset optimization.
  - `buildOriginFlowChain` is diagnostic-oriented provenance tracing; if flow modeling is incomplete, explanations degrade even if primary analysis still works.
- Study notes: this is the forward counterpart to `LiveOrigins`; facts like `Issue`, `OriginFlow`, `Expire`, and `KillOrigin` likely dominate its transfer function.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Loans.h`
- Purpose: defines borrowed-storage representation (`AccessPath`, `Loan`) and storage/ID management (`LoanManager`).
- Important symbols:
  - `LoanID` typed wrapper.
  - `AccessPath` kinds: `ValueDecl`, `MaterializeTemporary`, `PlaceholderParam`, `PlaceholderThis`, `NewAllocation`.
  - `Loan` storing ID, access path, and issuing expression (nullable for placeholders).
  - `LoanManager::createLoan`, `getLoan`, `getLoans`.
- Dependencies: AST decl/expr nodes, `Utils`, LLVM raw streams.
- Integration role: canonical storage identity for the lifetime analysis; `IssueFact` and `ExpireFact` refer to loans/access paths rather than raw AST alone.
- Risks / subtle points:
  - Access-path modeling is intentionally incomplete: comment explicitly notes missing field/subscript/general heap/global modeling.
  - Placeholder paths never expire within the function, which is a strong interprocedural assumption about caller-owned storage.
- Study notes: important to separate “origin” from “loan”: origins are carriers on pointer-like values; loans are the underlying borrowed storage identities.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/MovedLoans.h`
- Purpose: forward analysis tracking loans whose underlying storage has been moved.
- Important symbols:
  - `MovedLoansMap = ImmutableMap<LoanID, const Expr *>`.
  - `MovedLoansAnalysis` constructor and `getMovedLoans(ProgramPoint)`.
- Dependencies: `Facts`, `LiveOrigins`, `LoanPropagation`, CFG, `AnalysisDeclContext`.
- Integration role: enriches lifetime diagnostics by distinguishing moved-from storage from ordinary expiration/invalidation cases.
- Risks / subtle points:
  - Depends on both live-origins and loan-propagation results, so its correctness relies on consistent fact semantics across analyses.
- Study notes: the header shows moved-state is tracked per-loan with the responsible expression retained for diagnostics.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Origins.h`
- Purpose: symbolic origin system for pointer-like objects, including origin lists for multiple levels of indirection and manager APIs for declarations/expressions.
- Important symbols:
  - `OriginID`, `Origin` (points to `ValueDecl` or `Expr`, plus tracked `Type*`).
  - `OriginList`: linked structure representing nested indirection layers.
  - `OriginManager`: creation/retrieval APIs for decls, exprs, single-origin wrappers, implicit `this`, origin dumping, coverage stats.
  - Helper `doesDeclHaveStorage`.
- Dependencies: AST decl/expr/type APIs, `LifetimeStats`, `Utils`, `AnalysisDeclContext`, LLVM support.
- Integration role: origin lists are the abstract carriers used by facts and dataflow to represent what loans a variable/expression may hold.
- Risks / subtle points:
  - Expression origins depend on value category; lvalues get an implicit reference-like outer origin, which is a modeling choice users must understand.
  - `ExprToList` / `DeclToList` cache AST-node identity; reuse assumes AST immutability during analysis.
  - Lifetime-annotated non-pointer types are tracked via `LifetimeAnnotatedOriginTypes`, so origin tracking is broader than raw pointer/reference types.
- Study notes: this is the other foundational concept besides loans. Read the examples in comments; they explain the indirection-list model better than the API alone.

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Utils.h`
- Purpose: shared utility layer for lifetime analysis, mainly typed IDs and immutable-collection joins.
- Important symbols:
  - `utils::ID<Tag>` type-safe numeric ID wrapper with increment/comparison/FoldingSet profiling.
  - `join(ImmutableSet)` union helper.
  - `JoinKind` and `join(ImmutableMap)` key-wise merge helper with symmetric/asymmetric modes.
  - `llvm::DenseMapInfo` specialization for `ID<Tag>`.
- Dependencies: LLVM immutable maps/sets.
- Integration role: small but foundational support for all lifetime-analysis state structures (`LoanID`, `OriginID`, `FactID`, persistent map/set joins).
- Risks / subtle points:
  - Map join comments call out performance bottleneck from AVL-tree `ImmutableMap`; this is a likely scaling hotspot.
  - `Asymmetric` join is only valid when caller’s value-join operation has a left identity; misuse would silently compute wrong dataflow states.
- Study notes: this file explains core implementation choices for analysis state representation and why immutable structures are being used.
