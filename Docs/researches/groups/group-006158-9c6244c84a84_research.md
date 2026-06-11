## `sources/llvm-project/llvm/include/llvm/Analysis/Delinearization.h`
- Purpose: public interface for recovering multidimensional subscripts/sizes from linearized address expressions, mainly via `ScalarEvolution` over GEP-derived access functions.
- Important symbols: `collectParametricTerms`, `findArrayDimensions`, `computeAccessFunctions`, `delinearize`, fixed-size variants `findFixedSizeArrayDimensions` / `delinearizeFixedSizeArray`, result checker `validateDelinearizationResult`, and GEP helper `getIndexExpressionsFromGEP`.
- Dependencies: `ScalarEvolution`, `SCEV`, `GetElementPtrInst`, pass-manager printer plumbing via `DelinearizationPrinterPass`.
- Integration role: used by dependence/memory analyses that need array-shape recovery independent of source element types; comments explicitly position fixed-size mode as a future replacement for `getIndexExpressionsFromGEP`.
- Risks/study notes: this header is declaration-heavy; the algorithm is documented in detail here, including the 3-step parametric-size process and the assumption that common shape can be derived from shared step terms. Study the example because it encodes the intended semantics and corner cases around unknown outer dimensions.

## `sources/llvm-project/llvm/include/llvm/Analysis/DemandedBits.h`
- Purpose: function analysis computing which result bits are actually demanded by uses, enabling dead-bit reasoning and simplification.
- Important symbols: `DemandedBits::getDemandedBits(Instruction*)`, `getDemandedBits(Use*)`, `isInstructionDead`, `isUseDead`, and static transfer helpers `determineLiveOperandBitsAdd/Sub`.
- Dependencies: `APInt`, `KnownBits`, `AssumptionCache`, `DominatorTree`, new PM analysis class `DemandedBitsAnalysis`, and `DemandedBitsPrinterPass`.
- Integration role: consumers can ask for per-instruction or per-use liveness masks; analysis memoizes into `AliveBits`, `Visited`, and `DeadUses`.
- Risks/study notes: vector handling is lane-insensitive by design, so demandedness is conservative for vector elements. Non-integer types are accepted but treated as fully demanded, which avoids misuse but limits optimization precision.

## `sources/llvm-project/llvm/include/llvm/Analysis/DependenceAnalysis.h`
- Purpose: main memory dependence analysis API, implementing classic dependence-testing machinery over subscripts and loop nests.
- Important symbols: `Dependence`, `FullDependence`, `DependenceInfo::depends`, nested `DVEntry` direction/distance encoding, many private ZIV/SIV/RDIV/MIV tests, and delinearization helpers `tryDelinearize*`.
- Dependencies: `ScalarEvolution`, `LoopInfo`, `AAResults`, `SCEVUnionPredicate`, `Instruction`, legacy/new PM pass wrappers.
- Integration role: central query object for pairwise memory-reference dependence; richer `FullDependence` exposes loop levels, same-iteration-space-and-depth (“SameSD”) levels, direction vectors, distances, normalization, and runtime assumptions.
- Risks/study notes: this interface is large and analysis-heavy. Much of the complexity is in private helpers, so the header is valuable mostly for data model and algorithm taxonomy. Runtime-assumption handling is explicit; callers must decide whether to accept speculative dependences under generated checks.

## `sources/llvm-project/llvm/include/llvm/Analysis/DependenceGraphBuilder.h`
- Purpose: abstract template builder for dependence-graph construction, separating generic graph-population algorithm from graph-specific node/edge types.
- Important symbols: `AbstractDependenceGraphBuilder<GraphType>`, `populate()`, phases like `createFineGrainedNodes`, `createDefUseEdges`, `createMemoryDependencyEdges`, `simplify`, `createPiBlocks`, and pure virtual hooks such as `createFineGrainedNode`, `createMemoryEdge`, `mergeNodes`.
- Dependencies: `DependenceInfo`, `BasicBlock`, `Instruction`, `DenseMap`, `EquivalenceClasses`, `SmallVector`.
- Integration role: reusable scaffolding for DDG/PDG-like graphs; builder owns instruction/node ordinal maps used for deterministic ordering and SCC/pi-block handling.
- Risks/study notes: complexity note is explicit: worst-case `O(N^2)`. Subclasses must preserve invariants around node ownership/destruction and “mergeable” semantics; mistakes here would corrupt graph structure rather than analysis facts.

## `sources/llvm-project/llvm/include/llvm/Analysis/DomConditionCache.h`
- Purpose: lightweight cache mapping values to dominating conditional branches that may constrain them.
- Important symbols: `registerBranch`, `removeValue`, `conditionsFor`.
- Dependencies: `DenseMap<Value*, SmallVector<CondBrInst*>>`.
- Integration role: utility for `ValueTracking`-style reasoning; unlike `AssumptionCache`, this is caller-maintained and has no automatic invalidation.
- Risks/study notes: correctness depends entirely on external registration/removal discipline. `conditionsFor` returns an empty `ArrayRef` on misses, so stale state will silently degrade or mislead analyses if callers do not prune erased/changed values.

## `sources/llvm-project/llvm/include/llvm/Analysis/DomPrinter.h`
- Purpose: DOT printer/viewer support for dominator and post-dominator trees.
- Important symbols: `DOTGraphTraits<DomTreeNode*>`, specializations for `DominatorTree*` and `PostDominatorTree*`, viewer/printer pass structs such as `DomViewer`, `DomPrinter`, `PostDomPrinter`, plus legacy wrapper-pass factory declarations.
- Dependencies: DOT graph traits support, `PostDominators.h`, `IR/Dominators.h`.
- Integration role: presentation/debug surface only; no analysis logic beyond label selection and pass wiring.
- Risks/study notes: behavior is mostly formatting. The root label special-cases null blocks as “Post dominance root node”, which matters when reading postdom graphs with virtual roots.

## `sources/llvm-project/llvm/include/llvm/Analysis/DomTreeUpdater.h`
- Purpose: concrete LLVM-IR dominator/postdominator updater built on the generic updater template.
- Important symbols: `DomTreeUpdater`, `deleteBB`, `callbackDeleteBB`, destructor `~DomTreeUpdater() { flush(); }`, internal `CallBackOnDeletion`, `validateDeleteBB`, `forceFlushDeletedBB`.
- Dependencies: `GenericDomTreeUpdater`, `DominatorTree`, `PostDominatorTree`, `CallbackVH`, `std::function`.
- Integration role: standard mutation helper for CFG transforms that need DT/PDT kept synchronized under eager or lazy update strategies.
- Risks/study notes: deletion has strict preconditions called out in comments: pending-deletion blocks must not be mutated, and lazy mode keeps blocks temporarily valid in-function. The callback mechanism is tied to value-handle deletion semantics, so lifetime ordering matters.

## `sources/llvm-project/llvm/include/llvm/Analysis/DominanceFrontier.h`
- Purpose: API and pass wrappers for computing full dominance-frontier maps.
- Important symbols: template `DominanceFrontierBase<BlockT, IsPostDom>`, concrete `DominanceFrontier`, legacy `DominanceFrontierWrapperPass`, new PM `DominanceFrontierAnalysis`, printer pass.
- Dependencies: `DominatorTreeBase`, `SetVector`, `DenseMap`, CFG `GraphTraits`.
- Integration role: materializes frontiers for every block; comments explicitly warn it is more expensive than iterated-frontier/SSA-updater alternatives.
- Risks/study notes: this is intentionally broad and potentially expensive. Study the caution block first; the intended use is read-mostly scenarios needing all frontiers without intervening CFG changes.

## `sources/llvm-project/llvm/include/llvm/Analysis/DominanceFrontierImpl.h`
- Purpose: generic implementation of `DominanceFrontierBase`, including traversal and printing.
- Important symbols: `DFCalculateWorkObject`, `DominanceFrontierBase::print`, `dump`, `analyze`.
- Dependencies: `SmallPtrSet`, `Debug`, `raw_ostream`, dominance-tree APIs.
- Integration role: performs explicit worklist traversal over the dom tree, computing `DFlocal` then propagating child frontier contributions upward.
- Risks/study notes: comments mark this structure as effectively deprecated. The algorithm handles virtual roots for postdom specially; studying `analyze()` is useful to understand null-block/exit-node treatment and why forward doms assert a single real root.

## `sources/llvm-project/llvm/include/llvm/Analysis/EHUtils.h`
- Purpose: header-only utility to classify blocks reachable only through exception-handling paths.
- Important symbols: template `computeEHOnlyBlocks(FunctionT&, DenseSet<BlockT*>&)`.
- Dependencies: `DenseMap`, `DenseSet`, CFG predecessor/successor traversal, `isEHPad()`.
- Integration role: generic over function/block types; seeds start block as `NonEH`, EH pads as `EH`, and propagates status through a worklist.
- Risks/study notes: status lattice is simple (`Unknown < EH < NonEH`), so analysis is intentionally conservative. Only non-EH-pad successors are propagated through `AddSuccesors`, which is central to the “EH-only” definition here.

## `sources/llvm-project/llvm/include/llvm/Analysis/EphemeralValuesCache.h`
- Purpose: lazy cache of values that are only used transitively by `@llvm.assume`.
- Important symbols: `EphemeralValuesCache`, `ephValues()`, `clear()`, private `collectEphemeralValues`, and `EphemeralValuesAnalysis`.
- Dependencies: `AssumptionCache`, `SmallPtrSet`, new PM function analysis.
- Integration role: shared utility for analyses that want to ignore ephemeral assume-only computation when scanning “real” users.
- Risks/study notes: collection is deferred behind `Collected`; clients relying on freshness must call `clear()` after IR changes. The header reveals policy but not traversal details.

## `sources/llvm-project/llvm/include/llvm/Analysis/FloatingPointPredicateUtils.h`
- Purpose: LLVM-IR specialization layer over generic floating-point predicate utilities in SSA context.
- Important symbols: alias `FloatingPointPredicateUtils`, explicit specializations `queryDenormalMode`, `lookThroughFAbs`, `matchConstantFloat`, and inline wrappers `fcmpToClassTest` / `fcmpImpliesClass`.
- Dependencies: `GenericFloatingPointPredicateUtils`, `SSAContext`, `APFloat`, FP-class types.
- Integration role: lets analyses transform `fcmp` predicates into `llvm.is.fpclass`-style reasoning with LLVM-specific floating-point environment queries.
- Risks/study notes: the first `fcmpToClassTest` inline wrapper visibly passes `LookThroughSrc = true` in the call expression, which overwrites the parameter and always passes `true`; that looks like a likely bug or at least a surprising API mismatch worth checking in implementation/tests.

## `sources/llvm-project/llvm/include/llvm/Analysis/FunctionPropertiesAnalysis.h`
- Purpose: function-level structural/statistical feature extraction, including optional IR2Vec embedding capture.
- Important symbols: `FunctionPropertiesInfo` with many counters, static constructors `getFunctionPropertiesInfo(...)`, printer/statistics passes, and `FunctionPropertiesUpdater` for post-inlining maintenance.
- Dependencies: `IR2Vec`, `DominatorTree`, `LoopInfo`, `FunctionAnalysisManager`, `DenseSet`.
- Integration role: produces a rich feature vector for tooling, heuristics, or ML workflows; updater is tailored to `InlineFunction`-style localized CFG edits.
- Risks/study notes: many counters are aggregate heuristics, not semantic facts. Equality/operator support suggests regression testing use. Because embeddings depend on optional vocabulary, callers must distinguish scalar counters from ML-derived state.

## `sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdater.h`
- Purpose: generic eager/lazy updater for dominator-style trees, abstracting over forward and post-dominators and reused by IR and machine code.
- Important symbols: `UpdateStrategy`, `applyUpdates`, `applyUpdatesPermissive`, `splitCriticalEdge`, `getDomTree`, `getPostDomTree`, `flush`, pending-update indices, deleted-BB tracking.
- Dependencies: `ArrayRef`, `SmallSet`, tree-specific `UpdateType`.
- Integration role: central mutation protocol for CFG-changing passes; lazy mode batches updates and deferred block deletions until flush points.
- Risks/study notes: comments are strict about update legality and ordering. The API assumes IR/CFG has already been mutated before submission; violating that contract invalidates the internal edge-existence checks.

## `sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdaterImpl.h`
- Purpose: template implementation for the generic updater’s recalculation, batching, debug dumping, validity checks, and critical-edge handling.
- Important symbols: `recalculate`, `applyUpdates`, `applyUpdatesPermissive`, `applyUpdatesImpl`, `isUpdateValid`, `dropOutOfDateUpdates`, `splitDTCriticalEdges`, `splitPDTCriticalEdges`, `dump`.
- Dependencies: `SmallBitVector`, `Debug`, CFG successor/predecessor iteration.
- Integration role: realizes the lazy-update algorithm, including separate progress indices for DT vs PDT and special handling for critical-edge splits.
- Risks/study notes: lazy-mode state machine is the key study target. `applyUpdatesPermissive` intentionally filters duplicate/invalid updates by inspecting current CFG; that is convenient but only safe because callers must preserve per-edge update order.

## `sources/llvm-project/llvm/include/llvm/Analysis/GlobalsModRef.h`
- Purpose: module-level alias/mod-ref analysis specialized for globals and interprocedural global effects.
- Important symbols: `GlobalsAAResult`, sets such as `NonAddressTakenGlobals` / `IndirectGlobals`, per-function `FunctionInfos`, SCC map, AA overrides `alias`, `getModRefInfo`, `getMemoryEffects`, plus new/legacy pass wrappers.
- Dependencies: `AliasAnalysis`, `CallGraph`, `TargetLibraryInfo`, `CallbackVH`, `DataLayout`.
- Integration role: enriches AA with global-specific no-alias and mod/ref facts, especially for globals whose addresses do not escape and for owned indirect-global memory.
- Risks/study notes: analysis lifetime is tied to deletion callbacks on tracked values. Precision depends on whole-module/call-graph inspection; unknown local-linkage functions and escaping pointers degrade results conservatively.

## `sources/llvm-project/llvm/include/llvm/Analysis/GuardUtils.h`
- Purpose: helper APIs for recognizing and decomposing guard and widenable-condition patterns.
- Important symbols: `isGuard`, `isWidenableCondition`, `isWidenableBranch`, `isGuardAsWidenableBranch`, both `parseWidenableBranch` overloads, `parseWidenableGuard`, `extractWidenableCondition`.
- Dependencies: `User`, `Use`, `Value`, `BasicBlock`, `SmallVectorImpl`.
- Integration role: shared normalization layer for passes that reason about deopt-style guards and `llvm.experimental.widenable.condition`.
- Risks/study notes: matching is semantic/pattern-based, not type-based alone. The second parser overload exposes mutable `Use*`, signaling this header is meant for transforms as well as analysis.

## `sources/llvm-project/llvm/include/llvm/Analysis/HashRecognize.h`
- Purpose: loop analysis for recognizing hash/polynomial computations, currently focused on CRC-like patterns.
- Important symbols: `CRCTable`, `PolynomialInfo`, `HashRecognize::recognizeCRC`, `getResult`, `genSarwateTable`, printer pass.
- Dependencies: `Loop`, `ScalarEvolution`, `APInt`, `std::variant`, `LoopAnalysisManager`.
- Integration role: identifies loops that can be replaced by lookup-table methods or target-specific instructions and can synthesize a 256-entry CRC table from a generating polynomial.
- Risks/study notes: result API uses `variant<PolynomialInfo, StringRef>` for detailed recognition outcome and `optional<PolynomialInfo>` for success-only consumption. Because only declarations are visible, the exact recognition envelope is not inferable from this header alone.

## `sources/llvm-project/llvm/include/llvm/Analysis/HeatUtils.h`
- Purpose: utility declarations for profile-heat reporting.
- Important symbols: `getNumOfCalls`, `getMaxFreq`, `getHeatColor(uint64_t, uint64_t)`, `getHeatColor(double)`.
- Dependencies: `BlockFrequencyInfo`, `Function`, `std::string`.
- Integration role: presentation helper for tools/passes that colorize hotness based on call counts or block frequency.
- Risks/study notes: this is a pure declaration header; semantics beyond comments are not visible. Call-count and heat mapping policies live elsewhere.

## `sources/llvm-project/llvm/include/llvm/Analysis/IR2Vec.h`
- Purpose: core IR2Vec embedding infrastructure: vocabulary loading/storage, embedding arithmetic, embedder interfaces, and module/function passes.
- Important symbols: `IR2VecKind`, `ir2vec::Embedding`, `VocabStorage`, `Vocabulary`, `Embedder`, `SymbolicEmbedder`, `FlowAwareEmbedder`, `IR2VecVocabAnalysis`, printer passes, and CLI options in `ir2vec` namespace.
- Dependencies: LLVM IR types/instructions, JSON parsing, `CommandLine`, analysis managers, optional file-backed vocabulary loading.
- Integration role: provides learned vector representations for instructions/basic blocks/functions and is also consumed by other analyses such as `FunctionPropertiesAnalysis` and potentially ML-based inlining.
- Risks/study notes: large API surface with both flat-index and section-based vocabulary concepts. The header documents canonicalization rules for types/operands/predicates, which are central to compatibility. Flow-aware embeddings cache per-instruction vectors and therefore need explicit invalidation after IR mutation.

## `sources/llvm-project/llvm/include/llvm/Analysis/IRSimilarityIdentifier.h`
- Purpose: end-to-end framework for mapping IR to numeric sequences, finding repeated/similar regions, and grouping structurally similar candidates.
- Important symbols: `IRInstructionData`, `IRInstructionMapper`, `IRSimilarityCandidate`, `IRSimilarityIdentifier`, `SimilarityGroup(List)`, plus new/legacy pass wrappers.
- Dependencies: `InstVisitor`, `DenseMap`, `DenseSet`, bump allocators, IR instruction classes, pass managers.
- Integration role: wraps instructions with normalized structural metadata, hashes them to integers, then identifies repeated candidate regions and partitions them by structural equivalence.
- Risks/study notes: many behavioral knobs are exposed: whether branches, intrinsics, indirect calls, musttail calls, or callee names participate in matching. The header documents several explicit unsupported/illegal instruction classes, so similarity results are intentionally scoped and bounded by those exclusions.

## `sources/llvm-project/llvm/include/llvm/Analysis/IVDescriptors.h`
- Purpose: descriptors and recognizers for loop recurrences, reductions, and induction variables.
- Important symbols: `RecurKind`, `RecurrenceDescriptor`, nested `InstDesc`, `AddReductionVar`, `isReductionPHI`, `isFixedOrderRecurrence`, `InductionDescriptor`, `isInductionPHI`, `isFPInductionPHI`, `getCanonicalIntInduction`.
- Dependencies: `Loop`, `ScalarEvolution`, `PredicatedScalarEvolution`, `DemandedBits`, `AssumptionCache`, `DominatorTree`, `IntrinsicInst`, `StoreInst`.
- Integration role: canonical classification layer for vectorization and loop transforms, including integer/FP reductions, min/max/find patterns, and integer/pointer/FP inductions.
- Risks/study notes: this header encodes a lot of semantic policy. Min/max and find-pattern support has specialized rules around multiple uses and ordered FP math. Optional `DemandedBits`/`AssumptionCache` inputs indicate bitwidth minimization and assumption-aware reasoning are part of recognition.

## `sources/llvm-project/llvm/include/llvm/Analysis/IVUsers.h`
- Purpose: bookkeeping for “interesting” uses of induction-variable-derived expressions within a loop.
- Important symbols: `IVStrideUse`, `IVUsers`, `AddUsersIfInteresting`, `AddUser`, `getReplacementExpr`, `getExpr`, `getStride`, legacy/new PM pass wrappers.
- Dependencies: `Loop`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `ScalarEvolutionNormalization`, `CallbackVH`.
- Integration role: tracks reducible IV uses, supports post-inc transformation bookkeeping via `PostIncLoopSet`, and maintains an intrusive list of tracked uses.
- Risks/study notes: `IVStrideUse` is a `CallbackVH`, so use-tracking depends on deletion callbacks. `IVUsers` also records ephemeral assume-only values, which means user discovery is filtered for optimization relevance rather than raw operand use.

## `sources/llvm-project/llvm/include/llvm/Analysis/IndirectCallPromotionAnalysis.h`
- Purpose: profitability analysis for promoting profiled indirect calls to guarded direct calls.
- Important symbols: `ICallPromotionAnalysis`, `isPromotionProfitable`, `getProfitablePromotionCandidates`, `getPromotionCandidatesForInstruction`.
- Dependencies: `InstrProfValueData` and profile metadata from `InstrProf.h`.
- Integration role: reads value-profile annotations from an indirect call, sorts/selects profitable targets, and returns an owned mutable slice of candidate profile data.
- Risks/study notes: the returned candidate array is backed by internal storage and overwritten on the next query. The policy is profile-driven only; no CFG or target hooks are visible in this header.

## `sources/llvm-project/llvm/include/llvm/Analysis/IndirectCallVisitor.h`
- Purpose: simple visitor utilities for discovering indirect calls and likely vtable-address-producing instructions.
- Important symbols: `PGOIndirectCallVisitor`, `InstructionType`, `tryGetVTableInstruction`, `visitCallBase`, helpers `findIndirectCalls` and `findVTableAddrs`.
- Dependencies: `InstVisitor`, `CallBase`, `Instruction`, standard vectors.
- Integration role: front-end utility for PGO/instrumentation workflows that need either indirect callsites or the address-producing instruction feeding a virtual call.
- Risks/study notes: vtable detection is explicitly heuristic and comment-documented as approximate. Non-vtable profiled addresses are tolerated because later symbol lookup can discard mismatches.

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineAdvisor.h`
- Purpose: abstraction layer for inlining decision engines, spanning default heuristics, ML-backed modes, replay modes, and plugin-provided advisors.
- Important symbols: `InliningAdvisorMode`, `InlinePass`, `InlineContext`, `InlineAdvice`, `DefaultInlineAdvice`, `InlineAdvisor`, `DefaultInlineAdvisor`, `PluginInlineAdvisorAnalysis`, `InlineAdvisorAnalysis`, and helper APIs like `shouldInline`, `emitInlinedInto`, `setInlineRemark`.
- Dependencies: CGSCC/new PM infrastructure, `InlineCost`, `LazyCallGraph`, ORE, imported-function stats, optional IR2Vec initialization path.
- Integration role: decouples callsite evaluation from the inliner driver, and preserves a record/reward lifecycle through `InlineAdvice` so training/logging advisors can observe actual outcomes.
- Risks/study notes: the contract is strict: exactly one `record*` path must be called for each advice object, enforced by destructor assertions. The module analysis owns advisor creation and invalidation policy; plugin and ML modes extend the same interface without changing inliner callsites.
