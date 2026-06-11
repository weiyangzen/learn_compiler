## `sources/llvm-project/llvm/include/llvm/Analysis/InlineCost.h`
- Purpose: public API for LLVM’s inlining cost model and related pass plumbing. It exposes thresholds, result types, parameterization, and entry points used by the inliner and diagnostics.
- Important symbols: `InlineConstants` threshold/penalty constants; `CostBenefitPair`; `InlineCost` with sentinel `AlwaysInlineCost`/`NeverInlineCost`; `InlineResult`; `InlineParams`; APIs such as `getInlineParams*`, `getInlineCost`, `getAttributeBasedInliningDecision`, `getInliningCostEstimate`, `getInliningCostFeatures`, `isInlineViable`.
- Dependencies: ties together IR (`CallBase`, `Function`), target hooks (`TargetTransformInfo`, `TargetLibraryInfo`), profiling (`BlockFrequencyInfo`, `ProfileSummaryInfo`), assumptions, ephemeral values, and remark emission.
- Integration role: central contract between inline heuristics/ML feature extraction and the pass pipeline; both new-PM pass `InlineCostAnnotationPrinterPass` and core inliner code consume it.
- Risks: `InlineCost` accessors assert on always/never sentinel states; `operator bool()` means “cost < threshold”, not mere validity; heavy APIs are explicitly expensive; thresholds are partly dynamic and caller-sensitive.
- Study notes: distinguish legality (`isInlineViable`, attribute-based decisions) from profitability (`getInlineCost`); note attribute names for per-function tuning and stack-size constraints.

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineModelFeatureMaps.h`
- Purpose: defines the feature layout shared by heuristic and ML-based inline models.
- Important symbols: macro inventories `INLINE_COST_FEATURE_ITERATOR` and `INLINE_FEATURE_ITERATOR`; enums `InlineCostFeatureIndex` and `FeatureIndex`; `InlineCostFeatures` fixed array; `InlineFeatures` dynamic vector; exported tensor/decision names (`DecisionName`, `InlineDecisionSpec`, etc.).
- Dependencies: `TensorSpec` for model binding, `Compiler.h` for ABI/export, and standard containers.
- Integration role: provides stable feature ordering/naming for model runners, logging, and translation from heuristic cost components to ML feature indices via `inlineCostFeatureToMlFeature`.
- Risks: feature order is ABI-like for models; changing macros or enum ordering breaks model compatibility. `FeatureIndex` is intentionally not a fixed-size “all features” enum because embeddings are runtime-sized.
- Study notes: `isHeuristicInlineCostFeature()` marks which cost entries directly contribute to the classic heuristic; non-cost features and embeddings extend that base.

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineOrder.h`
- Purpose: abstraction for prioritizing call sites during inlining.
- Important symbols: abstract `InlineOrder` interface (`size`, `push`, `pop`, `erase_if`), factory APIs `getDefaultInlineOrder`/`getInlineOrder`, and plugin hook `PluginInlineOrderAnalysis`.
- Dependencies: reuses `InlineParams`, `FunctionAnalysisManager`, `ModuleAnalysisManager`, `Module`, and `CallBase`.
- Integration role: decouples inliner scheduling policy from inlining legality/profitability; plugins can inject custom orderers through `ModuleAnalysisManager`.
- Risks: plugin factory is a raw function pointer and must be non-null; ordering implementations own mutation semantics for stored `CallBase*`, so stale pointers are a correctness risk after IR mutation.
- Study notes: this header defines extension points, not policy; actual default ordering lives elsewhere.

## `sources/llvm-project/llvm/include/llvm/Analysis/InstCount.h`
- Purpose: declares a function pass that counts instructions, likely for reporting/analysis rather than transformation.
- Important symbols: `InstCountPass`, constructor flag `IsPreOptimization`, `run(Function&, FunctionAnalysisManager&)`.
- Dependencies: only new-PM function pass machinery.
- Integration role: lightweight analysis/diagnostic pass that can differentiate pre-optimization vs other counting modes through its constructor flag.
- Risks: semantics of `IsPreOptimization` are not visible here; consumers need implementation knowledge for output meaning.
- Study notes: this is a minimal pass declaration, useful as a pointer to instrumentation/reporting code in the corresponding `.cpp`.

## `sources/llvm-project/llvm/include/llvm/Analysis/InstSimplifyFolder.h`
- Purpose: `IRBuilderFolder` implementation that uses `InstructionSimplify` plus target-aware constant folding.
- Important symbols: `InstSimplifyFolder`, internal `TargetFolder ConstFolder`, `SimplifyQuery SQ`, overrides like `FoldBinOp`, `FoldCmp`, `FoldGEP`, `FoldCast`, `FoldBinaryIntrinsic`, and pointer-cast creation helpers.
- Dependencies: `InstructionSimplify`, `TargetFolder`, `IRBuilderFolder`, `DataLayout`, fast-math flags, vector types.
- Integration role: lets IRBuilder reuse existing values or constants instead of always emitting new instructions, reducing IR churn and exposing simplifications early.
- Risks: simplification relies on `SimplifyQuery` built only from `DataLayout` here, so richer analyses are absent; most folds can return `nullptr`, so callers must still emit instructions. Exact/no-wrap flags are currently ignored in some overrides and passed only indirectly through generic simplifiers.
- Study notes: good example of layering: value simplification first, target constant folding fallback only for constant-only cast helpers shown here.

## `sources/llvm-project/llvm/include/llvm/Analysis/InstructionPrecedenceTracking.h`
- Purpose: cacheable framework for tracking the first “special” instruction in a basic block and answering dominance-like precedence queries within the same block.
- Important symbols: base `InstructionPrecedenceTracking` with cache `FirstSpecialInsts`, mutation hooks `insertInstructionTo`, `removeInstruction`, `removeUsersOf`, `clear`; subclasses `ImplicitControlFlowTracking` and `MemoryWriteTracking`.
- Dependencies: `DenseMap`, `BasicBlock`, `Instruction`; debug-only validation hooks enforce cache discipline.
- Integration role: supports transforms that need cheap checks such as “is there any implicit control flow before this instruction?” or “does a memory write precede this instruction in-block?”.
- Risks: correctness depends on explicit invalidation/update on IR mutation; stale caches are a primary hazard. Queries are only about the first special instruction in the same block, not full CFG dominance.
- Study notes: subclass responsibility is just `isSpecialInstruction`; the base class handles caching and incremental maintenance.

## `sources/llvm-project/llvm/include/llvm/Analysis/InstructionSimplify.h`
- Purpose: large public API for folding existing IR values/instructions into simpler values without creating new instructions.
- Important symbols: per-op simplifiers (`simplifyAddInst`, `simplifyICmpInst`, `simplifyGEPInst`, etc.), generic helpers (`simplifyCmpInst`, `simplifyUnOp`, `simplifyBinOp`, `simplifyCall`, `simplifyInstruction*`), replacement utilities (`simplifyWithOpReplaced`, `replaceAndRecursivelySimplify`), and `getBestSimplifyQuery`.
- Dependencies: `SimplifyQuery` is the main context carrier; optional analyses include TLI, DT, AC, loop-standard results, FP environment, and IR classes.
- Integration role: foundational simplification layer used by many optimizations and IRBuilder folders; enables constant folding, algebraic simplification, existing-value reuse, and recursive cleanup after RAUW.
- Risks: comments explicitly warn about undef/poison resolution and def-reachability assumptions; using results without replacing all uses can expose inconsistent undef resolutions. Some simplifications are only refinements unless flags/metadata are dropped.
- Study notes: newer code should prefer `SimplifyQuery`-based APIs over deprecated explicit-argument forms; `simplifyConstrainedFPCall` has the stronger guarantee that success implies side-effect freedom.

## `sources/llvm-project/llvm/include/llvm/Analysis/InteractiveModelRunner.h`
- Purpose: ML model runner that exchanges observations/advice with an external process, effectively turning LLVM into a “gym” client.
- Important symbols: `InteractiveModelRunner`, constructor parameters for input specs, advice spec, outbound/inbound pipe names; overrides `switchContext`, destructor, and private `evaluateUntyped`.
- Dependencies: `MLModelRunner`, `TensorSpec`, `TrainingLogger`, system error handling, file descriptors.
- Integration role: runtime bridge for external decision-makers controlling compiler choices through logged tensor observations and binary advice responses.
- Risks: protocol correctness is delegated to the external host; malformed or short replies can block the compiler. Pipe open order matters to avoid deadlock, and binary shape must match `OutputSpec`.
- Study notes: the logger format intentionally mirrors training logs without reward capture, so offline training and online advice share schema.

## `sources/llvm-project/llvm/include/llvm/Analysis/InterestingMemoryOperand.h`
- Purpose: compact data carrier describing a memory operand discovered during analysis/instrumentation.
- Important symbols: `InterestingMemoryOperand` fields `PtrUse`, `IsWrite`, `OpType`, `TypeStoreSize`, `Alignment`, optional mask/EVL/stride/byte-offset fields; helpers `getInsn()` and `getPtr()`.
- Dependencies: `Instruction`, `DataLayout`, `TypeSize`, alignment types.
- Integration role: packages the essential facts about loads/stores and vector-predicated/strided variants for consumers that scan memory operations.
- Risks: stores raw pointers into IR (`Use*`, `Value*`); IR mutation can invalidate them. `TypeStoreSize` is computed from `OpType` at construction, so later type changes are not reflected.
- Study notes: support for masked, VP, strided, and indexed accesses is explicit in the fields, which is relevant for vectorization and sanitizer-style analyses.

## `sources/llvm-project/llvm/include/llvm/Analysis/IteratedDominanceFrontier.h`
- Purpose: LLVM-IR specialization of generic iterated dominance frontier computation for `BasicBlock`.
- Important symbols: `IDFCalculator<IsPostDom>`, aliases `ForwardIDFCalculator`/`ReverseIDFCalculator`, and `ChildrenGetterTy<BasicBlock, IsPostDom>` with optional `GraphDiff` support.
- Dependencies: generic IDF support, `CFGDiff`, dominator tree base types.
- Integration role: exposes dominance-frontier calculation to SSA construction and related transforms, optionally against a CFG-diff view instead of the base graph.
- Risks: `GraphDiff` constructor asserts non-null; correctness of children enumeration depends on whether callers supply a diff or rely on raw CFG traversal.
- Study notes: most logic is in generic templates; this header mainly binds them to LLVM basic blocks and diff-aware child lookup.

## `sources/llvm-project/llvm/include/llvm/Analysis/KernelInfo.h`
- Purpose: declares a printer pass for GPU-kernel-related function properties.
- Important symbols: `KernelInfoPrinter`, stored `TargetMachine *TM`, `run(Function&, FunctionAnalysisManager&)`.
- Dependencies: new-PM function pass API and target-machine abstraction.
- Integration role: emits remarks/reporting tied to kernel analysis, keyed by target information.
- Risks: target-dependent behavior is implied by raw `TargetMachine*`; nullability/ownership rules are not expressed here.
- Study notes: points to `llvm/docs/KernelInfo.rst` for semantics; this header is just the pass surface.

## `sources/llvm-project/llvm/include/llvm/Analysis/LastRunTrackingAnalysis.h`
- Purpose: analysis for skipping idempotent passes when the IR has not changed since their last compatible run.
- Important symbols: `LastRunTrackingInfo` with `PassID`, `OptionPtr`, `CompatibilityCheckFn`; APIs `shouldSkip` and `update`; `LastRunTrackingAnalysis` as both function and module analysis.
- Dependencies: `DenseMap`, new-PM analysis mixins, `std::function`.
- Integration role: memoizes “last pass run state” at module/function scope so passes satisfying `P(P(x)) == P(x)` can be elided.
- Risks: compatibility is user-defined and type-erased; mismatched option types across runs would be unsafe if callers violate the contract. Conservative invalidation by pass manager is essential to soundness.
- Study notes: on change, tracked set resets to just the mutating pass; on no-change, the pass is added to the skip set.

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyBlockFrequencyInfo.h`
- Purpose: legacy-PM wrapper for on-demand `BlockFrequencyInfo` computation.
- Important symbols: template `LazyBlockFrequencyInfo<...>` with `setAnalysis`, `getCalculated`, `releaseMemory`; concrete `LazyBlockFrequencyInfoPass`.
- Dependencies: `BlockFrequencyInfo`, `LazyBranchProbabilityInfoPass`, `LoopInfo`, legacy `FunctionPass`.
- Integration role: lets passes declare BFI dependency without paying compute cost unless they actually ask for it.
- Risks: clients must request `getBFI()` before invalidating dependent analyses like loop info/BPI; otherwise cached inputs become stale. Only needed for legacy PM; new PM already computes analyses on demand.
- Study notes: templated core is reusable, but the main consumer here is the legacy pass wrapper.

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyBranchProbabilityInfo.h`
- Purpose: legacy-PM wrapper for on-demand `BranchProbabilityInfo`.
- Important symbols: `LazyBranchProbabilityInfoPass`, nested `LazyBranchProbabilityInfo`, `getBPI`, `getLazyBPIAnalysisUsage`, `initializeLazyBPIPassPass`, and `BPIPassTrait`.
- Dependencies: `BranchProbabilityInfo`, `LoopInfo`, `TargetLibraryInfo`, legacy `FunctionPass`.
- Integration role: companion to lazy BFI; `BPIPassTrait` allows generic code to work with either eager BPI or lazy wrapper types.
- Risks: same invalidation caveat as lazy BFI; the nested lazy object requires valid `Function`, `LoopInfo`, and optionally `TLI` at calculation time.
- Study notes: specialization of `BPIPassTrait<LazyBranchProbabilityInfoPass>` is what makes the lazy/eager abstraction usable by templated consumers.

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyCallGraph.h`
- Purpose: major new-PM interprocedural analysis that models both direct calls and potential calls via references, enabling stable CGSCC traversal and mutation-aware updates.
- Important symbols: `LazyCallGraph`; nested `Node`, `Edge`, `EdgeSequence`, `SCC`, `RefSCC`; mutation APIs on `RefSCC` and graph-level APIs such as `buildRefSCCs`, `insertEdge/removeEdge`, `removeDeadFunctions`, `addSplitFunction`; analysis/pass wrappers `LazyCallGraphAnalysis`, printer passes.
- Dependencies: IR/module/pass manager infrastructure, `TargetLibraryInfo`, allocators, graph traits, dense maps/sets, optional mutation callbacks.
- Integration role: core call-graph substrate for CGSCC optimizations like inlining and outlining. The explicit distinction between ref edges and call edges lets LLVM preserve safe bottom-up traversal under many local transformations.
- Risks: API is mutation-heavy and correctness-sensitive. Many methods have strict preconditions about SCC/RefSCC relationships and can be expensive (`insertIncomingRefEdge`, ancestor checks, internal edge removals). Node/edge objects can become “dead” rather than disappearing immediately, so stale pointers are a concern.
- Study notes: key conceptual split is SCC over call edges vs RefSCC over reference edges. Read comments around traversal invariants and mutation APIs carefully; this header is both data model and update protocol.

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyValueInfo.h`
- Purpose: lazy value-constraint analysis for constants, predicates, and integer ranges at instructions or CFG edges.
- Important symbols: `LazyValueInfo` query APIs (`getPredicateOnEdge`, `getPredicateAt`, `getConstant`, `getConstantRange*`, `threadEdge`, `forgetValue`, `eraseBlock`, `clear`); `LazyValueAnalysis`; printer pass; legacy wrapper pass.
- Dependencies: assumptions, dominator tree, constants/ranges, old/new PM support.
- Integration role: serves transforms that need context-sensitive facts without eagerly solving whole-function dataflow.
- Risks: stateful cache must be updated on CFG/value mutation; the API mixes old/new PM lifecycles and has explicit `releaseMemory`. Integer-range APIs only apply to integer-typed values.
- Study notes: `threadEdge` and per-edge queries show this is path-sensitive; implementation details are hidden behind `LazyValueInfoImpl`.

## `sources/llvm-project/llvm/include/llvm/Analysis/Lint.h`
- Purpose: lightweight IR linting focused on undefined behavior and suspicious constructions, distinct from structural verification.
- Important symbols: free functions `lintModule`, `lintFunction`; new-PM `LintPass` with `AbortOnError` and `printPipeline`.
- Dependencies: module/function IR plus pass-manager interfaces.
- Integration role: debugging/sanity-check utility for transformations and inputs.
- Risks: comments explicitly say module linting “plays games with PassManagers”; this is debug tooling, not a normal correctness guarantee. Exact checks live in `Lint.cpp`.
- Study notes: use it to catch semantic red flags the verifier may accept.

## `sources/llvm-project/llvm/include/llvm/Analysis/Loads.h`
- Purpose: collection of local analyses and helper utilities around load safety, dereferenceability, CSE/forwarding, pointer replacement, and pointer linearization.
- Important symbols: `isDereferenceablePointer`, `isDereferenceableAndAlignedPointer`, `isSafeToLoadUnconditionally`, loop-aware dereferenceability helpers, `mustSuppressSpeculation`, `FindAvailableLoadedValue`, `findAvailablePtrLoadStore`, `canReplacePointersIfEqual`, `LinearExpression`, `decomposeLinearExpression`, and tunable `DefMaxInstsToScan`.
- Dependencies: AA, assumptions, DT, SCEV/SE, loops, memory locations, `DataLayout`, command-line config.
- Integration role: foundational helper set for GVN, LICM, vectorization, speculation, and load/store simplification passes.
- Risks: many APIs are context-sensitive and only sound with correct `CtxI`/`ScanFrom`/analysis inputs. Backward scanning is bounded and may miss opportunities; metadata merging is caller-sensitive for load CSE.
- Study notes: the overload set separates raw dereferenceability from loop/SCEV-enhanced reasoning and from local backward scans.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopAccessAnalysis.h`
- Purpose: comprehensive loop memory-dependence and runtime-check analysis, primarily supporting legality decisions for vectorization.
- Important symbols: `VectorizerParams`; `MemoryDepChecker` and nested `Dependence`; `RuntimeCheckingPtrGroup`, `RuntimePointerChecking`, `PointerDiffInfo`; `LoopAccessInfo`; helper APIs like `replaceSymbolicStrideSCEV`, `getPtrStride`, `getPointersDiff`, `sortPtrAccesses`, `isConsecutiveAccess`, `getStartAndEndForAccess`; manager/analysis classes.
- Dependencies: AA, ScalarEvolution, dominance, loop info, TTI/TLI, assumptions, diagnostics, variants/optionals.
- Integration role: central legality engine for loop vectorization, combining compile-time dependence proof with runtime memcheck generation and SCEV predicate collection.
- Risks: very analysis-heavy and assumption-heavy. Results are only valid if required runtime SCEV/memory checks are emitted. Partial runtime checking is explicitly possible; not all unknowns are recoverable. Convergent ops can block insertion of otherwise-generated checks.
- Study notes: separate the layers: dependence classification, pointer grouping/check generation, and the higher-level `LoopAccessInfo` summary. The comments around safe distances and dependence types are the conceptual core.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopAnalysisManager.h`
- Purpose: new-PM infrastructure for per-loop analyses and proxies between loop and function analysis managers.
- Important symbols: `LoopStandardAnalysisResults`, `LoopAnalysisManager`, `LoopAnalysisManagerFunctionProxy` and specialized `Result`, `FunctionAnalysisManagerLoopProxy`, `getLoopPassPreservedAnalyses`.
- Dependencies: pass-manager templates, core loop/function analyses, optional `MemorySSA`.
- Integration role: formalizes the standard analysis bundle loop passes may assume and defines invalidation/ownership mechanics between function-level and loop-level caches.
- Risks: proxy result owns cleanup responsibilities and must track `MemorySSA` usage via `markMSSAUsed`; invalidation bugs here would poison loop-analysis cache correctness across the pipeline.
- Study notes: this header is infrastructure, not an analysis itself. The specialized proxy `Result` is the important part because loops are nested IR units with function-owned storage.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopCacheAnalysis.h`
- Purpose: estimates loop-nest cache behavior by grouping memory references and costing loops as if each were innermost.
- Important symbols: `IndexedReference`, reuse queries (`hasSpacialReuse`, `hasTemporalReuse`), `computeRefCost`; `CacheCost` with `getCacheCost`, `getLoopCost`, ordered `LoopCosts`; `LoopCachePrinterPass`.
- Dependencies: loop analysis manager, scalar evolution, dependence info, AA, TTI, instruction cost, optional temporal reuse threshold.
- Integration role: analytic support for loop-nest transformations such as interchange, using cache-footprint estimates rather than exact hardware simulation.
- Risks: analysis depends on successful delinearization and SCEV reasoning; invalid or complex references degrade precision. Results are heuristic estimates, not proofs.
- Study notes: the core abstraction is “reference groups” that approximate cache-line sharing through temporal/spatial reuse.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopInfo.h`
- Purpose: LLVM IR specialization of natural loop analysis plus rich loop-query/manipulation helpers and metadata utilities.
- Important symbols: `Loop` with invariance/hoisting helpers, induction/bounds APIs, guard/canonical/LCSSA/simplify/parallel checks, loop metadata mutation helpers, debug-location helpers; `LoopInfo`; `LoopAnalysis`, printer/verifier passes, legacy `LoopInfoWrapperPass`; many loop metadata helper functions.
- Dependencies: dominator tree, scalar evolution, MemorySSAUpdater, IR instructions/metadata, generic loop info templates, old/new PM.
- Integration role: one of the core function analyses used almost everywhere in loop transforms and legality checks.
- Risks: many helpers assume valid loop states such as simplify form, rotated form, or LCSSA. Mutation helpers like `erase` update the forest without immediately deleting loop objects, so lifetime/cached-pointer issues matter.
- Study notes: this header is broad. High-value areas are `LoopBounds`, LCSSA-preservation checks, and loop metadata helpers for transformation control.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopIterator.h`
- Purpose: ordered traversal helpers for blocks inside a loop body.
- Important symbols: `LoopBodyTraits`; `LoopBlocksDFS` storing postorder/RPO numbers; `LoopBlocksRPO`; `LoopBlocksTraversal`.
- Dependencies: `PostOrderIterator`, `LoopInfo`, CFG successor iteration, dense maps.
- Integration role: gives passes a reusable DFS/postorder/reverse-postorder over loop-contained basic blocks, including ill-formed loops whose backedge was removed.
- Risks: traversal includes subloop blocks; it is not a “current loop only, excluding nested loops” iterator. Correctness depends on `LoopInfo` containment rather than pure CFG shape.
- Study notes: `LoopBodyTraits` excludes the header on child traversal, thereby naturally omitting backedges.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopNestAnalysis.h`
- Purpose: represents and analyzes loop nests, especially perfect nesting structure.
- Important symbols: `LoopNest`, `getLoopNest`, `arePerfectlyNested`, `getInterveningInstructions`, `getMaxPerfectDepth`, `skipEmptyBlockUntil`, `getPerfectLoops`, `getNestDepth`; `LoopNestAnalysis`; printer pass.
- Dependencies: loop analysis manager, `LoopInfo`, `ScalarEvolution`, STL helpers.
- Integration role: higher-level structural summary above individual `Loop` objects, useful for interchange/fusion/tiling-style reasoning.
- Risks: perfect-nest classification relies on structural/SCEV conditions and may reject valid-but-complex nests. `getInnermostLoop()` can return null when the nest has multiple deepest loops.
- Study notes: loops are stored in breadth-first order, which affects APIs like `getInnermostLoop` and depth queries.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopPass.h`
- Purpose: legacy pass-manager interfaces for loop passes and loop pass management.
- Important symbols: abstract `LoopPass` with `runOnLoop`, initialization/finalization hooks, `skipLoop`; `LPPassManager`; `LCSSAVerificationPass`.
- Dependencies: legacy pass manager infrastructure, `LoopInfo`, `FunctionPass`, PM stack/data manager types.
- Integration role: old-PM execution framework for loop transforms, including queueing loops, deletion tracking, and preservation checks.
- Risks: legacy PM complexity is high; `LPPassManager` manages mutable loop queues and deleted-loop state explicitly. Pass suitability depends on preserving higher-level analyses, enforced via `preparePassManager`.
- Study notes: useful mostly when reading older LLVM passes; new code tends to use loop pass manager from the new PM.

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopUnrollAnalyzer.h`
- Purpose: simulates simplifications exposed by complete loop unrolling to estimate optimization payoff.
- Important symbols: `UnrolledInstAnalyzer`, per-iteration constructor using `Iteration`, `SimplifiedValues`, `ScalarEvolution`, `Loop`; internal `SimplifiedAddress`; visitor overrides for generic instructions, binary ops, loads, casts, compares, and PHIs.
- Dependencies: `InstVisitor`, `ScalarEvolution`, dense maps, `APInt`, loop context.
- Integration role: feeds loop unroll heuristics by modeling constant propagation and chained simplifications that become possible after unrolling.
- Risks: this is predictive rather than transforming analysis, so precision depends on SCEV and local simplification quality. Cached simplified addresses/values are iteration-specific and must not be reused across mismatched contexts.
- Study notes: the main mental model is “symbolically execute one unrolled iteration with known iteration number and remember simplified values.”
