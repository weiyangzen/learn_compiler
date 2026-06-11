## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Transfer.cpp`
- Purpose: statement/expr transfer layer for Clang’s flow-sensitive framework; `transfer()` dispatches into `TransferVisitor`, which mutates `Environment` and encodes built-in semantics for assignments, casts, calls, temporaries, records, conditionals, and returns.
- Important symbols: `StmtToEnvMap` bridges CFG-stmt locations to per-block environments; helpers like `evaluateBooleanEquality`, `maybeUnpackLValueExpr`, and `propagateValueOrStorageLocation` centralize symbolic value propagation; `transferInlineCall` enables context-sensitive descent using `NoopAnalysis` plus nested `runDataflowAnalysis`.
- Dependencies/integration/risk/study notes: tightly coupled to `Environment`, `Value` subclasses, `AdornedCFG`, record field modeling, and CFG shape; many operations are intentionally partial (`FIXME`s for integers, arrays, member pointers, alias sets, recursion, NRVO), so unsupported constructs degrade to fresh/unknown values or no modeling; study alongside `Environment` join rules and `TypeErasedDataflowAnalysis.cpp` to understand when these transfers run and where branch assumptions enter.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/TypeErasedDataflowAnalysis.cpp`
- Purpose: generic CFG fixpoint engine for type-erased dataflow analyses; owns block input computation, built-in transfer sequencing, worklist iteration, widening, branch refinement, and callback replay.
- Important symbols: `AnalysisContext` packages CFG/analysis/log/state; `JoinedStateBuilder` joins lattice+environment while minimizing copies; `computeBlockInputState`, `builtinTransfer`, and `transferCFGBlock` are the execution core; `runTypeErasedDataflowAnalysis` is the public driver with visit limits and convergence checks.
- Dependencies/integration/risk/study notes: depends on `CFG`, `AdornedCFG`, `Environment::join/widen`, `Transfer.cpp`, logger options, and backedge detection; notable edge-case handling includes temporary-dtor+noreturn CFG shapes and terminator-only expressions; risk areas are builtin-vs-user transfer asymmetry for terminator conditions, recursion FIXME in inline calls, and scalability controlled by `MaxBlockVisits`.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Value.cpp`
- Purpose: support routines for `Value` equivalence and printing in the flow-sensitive framework.
- Important symbols: `areEquivalentValues` treats pointer values as equivalent when pointee `StorageLocation`s match, treats `TopBoolValue` instances as equivalent by kind, and rejects equality when properties are present; `operator<<` prints kind-specific debug representations.
- Dependencies/integration/risk/study notes: integrates with pointer alias modeling and debug dumps from the broader environment; equivalence is intentionally shallow and punts richer semantic equality to analysis-specific models, so joins/comparisons can be conservative; useful to read with `Value.h` and environment join code.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/WatchedLiteralsSolver.cpp`
- Purpose: SAT solver backend for dataflow formulas using a watched-literals style propagation/search loop.
- Important symbols: `WatchedLiteralsSolverImpl` stores CNF, watched lists (`WatchedHead`, `NextWatched`), decision stack (`LevelVars`, `LevelStates`), ternary assignments, and `ActiveVars`; `solve()` performs unit propagation, decisions, backtracking, and returns `Solver::Result` with remaining iteration budget.
- Dependencies/integration/risk/study notes: depends on `buildCNF`, `Formula`, `CNFFormula`, and `Solver`; it mutates clause literal order to maintain the “watched literal is first” invariant and uses many asserts to protect internal consistency; risks are heuristic decision quality, timeout sensitivity via `MaxIterations`, and reliance on CNF construction correctness rather than clause learning/CDCL sophistication.

## `sources/llvm-project/clang/lib/Analysis/IntervalPartition.cpp`
- Purpose: partitions CFGs into intervals and computes interval-based weak topological orderings for reducibility analysis.
- Important symbols: templated `buildInterval`, `fillIntervalNode`, and `partitionIntoIntervalsImpl` work over either `CFGBlock` or `CFGIntervalNode`; `getIntervalWTO` repeatedly collapses interval graphs until one node remains or reducibility fails.
- Dependencies/integration/risk/study notes: depends on CFG predecessor/successor structure and `CFGIntervalGraph`/`CFGIntervalNode` types; uses reachability-by-partition state rather than full dominator logic; risk is algorithm sensitivity to irreducible graphs and O(n)-style containment checks in small vectors, which are acceptable only under the expected small interval sizes.

## `sources/llvm-project/clang/lib/Analysis/IssueHash.cpp`
- Purpose: builds stable-enough issue identity strings and MD5 hashes from checker name, declaration context, source column, normalized source line, and warning text.
- Important symbols: `GetSignature` normalizes overload-relevant function signatures and collapses template instantiations to the primary pattern; `NormalizeLine` lexes a source line to strip leading trivia and rebuild token text; `getIssueString` and `getIssueHash` are the exported APIs.
- Dependencies/integration/risk/study notes: depends on AST decl/type APIs, `SourceManager`, raw `Lexer`, and `llvm::MD5`; integration role is diagnostic dedup/stability, not semantic analysis; risks are hash churn under source formatting/token changes, dependence on expansion locations, and intentionally ignoring some contextual dimensions beyond the normalized line and decl signature.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/CMakeLists.txt`
- Purpose: build definition for the `clangAnalysisLifetimeSafety` library.
- Important symbols/configuration: lists implementation units (`Checker.cpp`, `Facts*.cpp`, `Lifetime*.cpp`, `Loans.cpp`, etc.) and links against `clangAST`, `clangAnalysis`, and `clangBasic`.
- Dependencies/integration/risk/study notes: this is the module boundary for lifetime-safety analysis inside Clang’s analysis library; configuration is minimal, so source membership here is the authoritative view of the current subsystem slice; study this first to see which compilation units belong to the feature.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Checker.cpp`
- Purpose: final diagnostic pass for lifetime safety; consumes propagated loans, moved-loan state, and origin liveness to emit use-after-scope/return/invalidation warnings plus attribute suggestions and inferred annotations.
- Important symbols: `LifetimeChecker` owns maps for pending warnings and annotation diagnostics; `checkExpiry`, `checkInvalidation`, and `checkAnnotations` populate those maps; `issuePendingWarnings`, `suggestAnnotations`, `reportNoescapeViolations`, `reportLifetimeboundViolations`, `reportMisplacedLifetimebound`, and `inferAnnotations` turn analysis facts into frontend-facing actions.
- Dependencies/integration/risk/study notes: depends heavily on `FactManager`, `LoanPropagationAnalysis`, `MovedLoansAnalysis`, `LiveOriginsAnalysis`, annotation helpers, and `LifetimeSafetySemaHelper`; main risks are heuristic dominance handling (`Must/Maybe`), special cases around moved loans and cross-TU decl selection, and partial coverage for invalidated return escapes/TODO annotation kinds; this is the best file to read after understanding the fact vocabulary.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Dataflow.h`
- Purpose: lightweight CRTP dataflow driver used by lifetime-safety analyses instead of the newer flow-sensitive framework.
- Important symbols: `Direction`, `ProgramPoint`, and template `DataflowAnalysis<Derived,LatticeType,Dir>`; it stores per-block in/out states and per-fact point states, runs forward/backward worklists, and dispatches fact-specific `transfer()` overloads by `Fact::Kind`.
- Dependencies/integration/risk/study notes: integrates `CFG`, `AnalysisDeclContext`, `FactManager`, and `DataflowWorklist`; joins happen at block entry and transfer is fact-sequential within blocks; risks are simplicity-driven limitations called out in comments (“maybe use the dataflow framework”), especially around convergence behavior and lack of richer environment modeling.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Facts.cpp`
- Purpose: debug/inspection support and small utilities for the lifetime fact graph.
- Important symbols: each `Fact` subtype implements `dump()`; `FactManager::getTestPoints` maps synthetic annotations to `ProgramPoint`s; `FactManager::dump` prints block-ordered fact streams; `getBlockContaining` linearly finds the block facts containing a specific point.
- Dependencies/integration/risk/study notes: depends on `LoanManager`, `OriginManager`, `PostOrderCFGView`, and the concrete fact classes; this file is operationally secondary but essential for debugging and tests that reason via named test points; `getBlockContaining` is linear and explicitly non-optimized.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/FactsGenerator.cpp`
- Purpose: lowers AST/CFG events into lifetime analysis facts: loan issuance, origin flow, use/write, expiration, escapes, moves, invalidations, and test points.
- Important symbols: `FactsGenerator::run()` walks CFG elements in post-order block traversal; numerous `Visit*` handlers encode semantics for declarations, casts, calls, assignments, temporaries, lambdas, `new/delete`, conditionals, and constructors; helper routines like `flow`, `handleFunctionCall`, `handleAssignment`, and `issuePlaceholderLoans` are the semantic core.
- Dependencies/integration/risk/study notes: this is the bridge between Clang AST/CFG and the lifetime subsystem’s fact IR, relying on `OriginManager`, `LoanManager`, annotation utilities, and CFG cleanup/lifetime-end elements; risk is high because many behaviors are heuristic or partial (`TODO`/`FIXME` for arrays, deref assignments, placement new details, lambda inner origins, null loans); study this with `Origins.cpp` and `LifetimeAnnotations.cpp` to understand why specific facts are generated.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LifetimeAnnotations.cpp`
- Purpose: policy/helpers for interpreting lifetime-related attributes and library heuristics (`lifetimebound`, `noescape`, GSL owner/pointer, STL invalidation/move rules).
- Important symbols: decl-merging helpers (`getDeclWithMergedLifetimeBoundAttrs`), implicit-object attribute lookup, `implicitObjectParamIsLifetimeBound`, `shouldTrackImplicitObjectArg/FirstArgument/SecondArgument`, GSL type predicates, invalidation detection (`isInvalidationMethod`), and special-case helpers like `isUniquePtrRelease` and `destructsFirstArg`.
- Dependencies/integration/risk/study notes: integrates AST attrs/types/redecls/template specialization info and feeds both fact generation and checking; much of the subsystem’s precision depends on these name- and attribute-based heuristics, so risks are false positives/negatives when library APIs fall outside curated sets or redecl/template attribute propagation is incomplete; this file effectively defines the analysis’s semantic policy surface.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LifetimeSafety.cpp`
- Purpose: top-level orchestration of the lifetime safety pipeline for one function.
- Important symbols: `LifetimeSafetyAnalysis::run()` builds `FactManager`, runs `FactsGenerator`, then `LoanPropagationAnalysis`, `LiveOriginsAnalysis`, `MovedLoansAnalysis`, and finally `runLifetimeChecker`; `runLifetimeSafetyAnalysis` exposes the subsystem and optionally collects stats.
- Dependencies/integration/risk/study notes: integrates `AnalysisDeclContext`, `CFG`, all lifetime sub-analyses, frontend helper hooks, and debug channels; it guards execution with `LifetimeSafetyMaxCFGBlocks`, so large CFGs are silently skipped except for debug logging; this is the subsystem entrypoint and the best place to map phase ordering.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LifetimeStats.cpp`
- Purpose: prints aggregate “missing origins” statistics collected by lifetime analysis.
- Important symbols: `printStats` reports counts by `QualType`, by statement class name, and total missing origins.
- Dependencies/integration/risk/study notes: depends on `LifetimeSafetyStats` and `QualType` rendering; purely diagnostic/telemetry, not part of transfer logic; typo-like comments (“staticstics”, “Lifetimesafety”) suggest low criticality, but the output is useful when expanding origin coverage.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LiveOrigins.cpp`
- Purpose: backward dataflow computing which origins are live at each fact and why, including certainty (`Must` vs `Maybe`) and a causing fact pointer.
- Important symbols: local `Lattice` wraps `LivenessMap`; `AnalysisImpl` implements `join` plus transfers for `UseFact`, `OriginEscapesFact`, `IssueFact`, `OriginFlowFact`, `KillOriginFact`, and `ExpireFact`; `LiveOriginsAnalysis` is the pimpl wrapper.
- Dependencies/integration/risk/study notes: built on `Dataflow.h`, `FactManager`, and persistent map factories; its join deliberately demotes one-sided liveness to `Maybe` and chooses lexically earlier causing facts for determinism; correctness risk centers on this abstraction choice, since diagnostic dominance in `Checker.cpp` depends directly on the `Must/Maybe` distinction.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LoanPropagation.cpp`
- Purpose: forward dataflow mapping origins to the sets of loans they currently hold.
- Important symbols: prepass `computePersistentOrigins` splits origins into cross-block vs block-local; local `Lattice` stores `PersistentOrigins` and `BlockLocalOrigins`; transfers handle `IssueFact`, `OriginFlowFact`, `KillOriginFact`, and `ExpireFact`; `buildOriginFlowChain` reconstructs a same-block provenance chain for a loan.
- Dependencies/integration/risk/study notes: depends on `FactManager`, `LoanSet`/`OriginLoanMap` factories, and `Utils` joins; optimization strategy is explicit: only persistent origins participate in block joins, improving cost but making state layout nontrivial; provenance reconstruction currently stops at block boundaries, a documented limitation with diagnostic impact.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Loans.cpp`
- Purpose: debug printing for lifetime loans and access paths.
- Important symbols: `AccessPath::dump` renders the discriminated path kinds (`ValueDecl`, temporary, placeholder param/`this`, `new` allocation); `Loan::dump` prints loan ID plus path.
- Dependencies/integration/risk/study notes: integrates with diagnostics/debug dumps throughout the lifetime subsystem; behavior is intentionally simple and pointer-address-heavy for temporaries/allocations; useful mostly when reading `FactManager::dump` output.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/MovedLoans.cpp`
- Purpose: forward dataflow tracking loans whose storage-equivalent value has been moved from, to suppress or refine later lifetime diagnostics.
- Important symbols: local `Lattice` wraps `MovedLoansMap`; `AnalysisImpl::transfer(const MovedOriginFact&)` finds immediately moved loans, then marks live loans with matching `AccessPath` as moved, recording the move expression; join prefers the lexically earliest move expression.
- Dependencies/integration/risk/study notes: depends on `LoanPropagationAnalysis`, `LiveOriginsAnalysis`, `LoanManager`, and `Dataflow.h`; precision is path-based rather than alias-based, so it intentionally tracks “same access path” invalidation rather than arbitrary equivalence; read together with `Checker.cpp` to see how moved expressions downgrade dangling diagnostics.

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Origins.cpp`
- Purpose: creates and manages per-decl/per-expr origin lists, including recursive origin shape for pointer/reference-like types and tracked record-like return types.
- Important symbols: `OriginManager::hasOrigins` decides which types/exprs participate; `getOrCreateList` shares origin lists across decl refs, `this`, member accesses, and glvalue wrappers; `buildListForType` recursively constructs nested origin levels; auxiliary visitors collect missing-origin stats and lifetime-annotated return types.
- Dependencies/integration/risk/study notes: central dependency for fact generation, stats, and annotation-driven tracking; many semantics hinge on origin sharing and GLValue wrapping rules, especially the extra outer origin for non-reference decl expressions; risks are incomplete type coverage, lambda-only record heuristics, and subtle aliasing behavior around references and temporaries.

## `sources/llvm-project/clang/lib/Analysis/LiveVariables.cpp`
- Purpose: classic source-level live-variable/live-expression analysis over Clang CFGs, independent of the newer flow-sensitive framework.
- Important symbols: `LiveVariablesImpl` stores block-begin/end and statement liveness maps; `TransferFunctions` walks statements backward, marking exprs/decls/bindings live or dead with special handling for assignments, conditionals, blocks, destructors, decompositions, and Objective-C constructs; `computeLiveness` runs a backward worklist until convergence.
- Dependencies/integration/risk/study notes: depends on `AnalysisDeclContext`, `CFG`, immutable-set factories, and source-level AST quirks; it includes many special cases to match CFG/Ast mismatches (`PseudoObjectExpr`, `ExprWithCleanups`, logical conditions, VLA sizes), so maintenance risk is semantic drift as CFG generation evolves; useful as a contrast with the lifetime subsystem’s fact-based analyses.
