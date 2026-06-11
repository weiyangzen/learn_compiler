## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/UnrollLoop.h`
- Purpose: public interface for loop unrolling utilities; exposes transformation entry points, metadata helpers, cost estimation, and option structs, but not pass policy.
- Important symbols: `LoopUnrollResult`, `UnrollLoopOptions`, `UnrollLoop`, `UnrollRuntimeLoopRemainder`, `UnrollAndJamLoop`, `simplifyLoopAfterUnroll`, `UnrollCostEstimator`, `computeUnrollCount`, `gatherUnrollingPreferences`, `UnrollPragmaInfo`.
- Dependencies/config: tightly coupled to LLVM loop analyses and transforms (`LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`, `AAResults`, `OptimizationRemarkEmitter`). Metadata keys `llvm.loop.unroll.followup_*` are part of the external IR contract.
- Integration role: central utility layer used by loop-unroll/vectorization passes to decide counts, preserve/update analyses, honor pragmas, and attach/recover loop metadata.
- Risks: API has many booleans and optional outputs, so call-site misuse is easy; behavior depends on correct preservation of `LCSSA`, SCEV invalidation (`ForgetAllSCEV`), and runtime-trip-count settings. `NewLoopsMap` and remainder-loop outputs imply structural CFG mutation that downstream passes must track carefully.
- Study notes: `UnrollCostEstimator` exposes both legality (`canUnroll`) and size heuristics; `canParallelizeReductionWhenUnrolling` hints at interaction between unrolling and reduction parallelization.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/VNCoercion.h`
- Purpose: helper routines for value-numbering/GVN-style passes to recover a loaded value from a must-alias store/load/mem intrinsic of a different type.
- Important symbols: `canCoerceMustAliasedValueToLoad`, `coerceAvailableValueToLoadType`, `analyzeLoadFromClobberingStore/Load/MemInst`, `getValueForLoad`, `getConstantValueForLoad`, `getMemInstValueForLoad`, `getConstantMemInstValueForLoad`.
- Dependencies/config: works on IR typing plus `DataLayout`; insertion APIs require `IRBuilderBase` or `Instruction *InsertPt`, so callers control placement and dominance.
- Integration role: lets memory-optimization passes avoid redundant loads by bit-extracting or reinterpreting existing memory-producing operations.
- Risks: correctness depends on exact byte offsets and layout; constant-only helpers are deliberately stricter. The APIs return sentinel failure values (`false`, `nullptr`, `-1`) rather than structured diagnostics.
- Study notes: the separation between `analyze*` and `get*` is important: first prove extractability, then materialize IR only if profitable/legal.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ValueMapper.h`
- Purpose: generic remapping framework for cloning/linking IR values, constants, instructions, functions, and metadata.
- Important symbols: `ValueToValueMapTy`, `ValueMapTypeRemapper`, `ValueMaterializer`, `RemapFlags`, `ValueMapper`, plus convenience wrappers `MapValue`, `MapMetadata`, `RemapInstruction`, `RemapFunction`, `RemapDbgRecord`.
- Dependencies/config: depends on `ValueMap`, `WeakTrackingVH`, metadata support, and debug-record infrastructure. `RemapFlags` encode major policy knobs such as `RF_NoModuleLevelChanges`, `RF_IgnoreMissingLocals`, `RF_NullMapMissingGlobalValues`, `RF_ReuseAndMutateDistinctMDs`, `RF_DoNotRemapAtoms`, `RF_Importing`.
- Integration role: foundational utility for IR cloning, linking, importing, and metadata rewriting; `schedule*()` APIs show it also supports deferred/lazy remapping workflows.
- Risks: flags compose nontrivially; comments explicitly warn that some APIs ignore some flags, and `RF_NullMapMissingGlobalValues` is illegal with `RF_IgnoreMissingLocals`. `ValueMaterializer` callbacks cannot recursively call top-level mapping APIs.
- Study notes: this header is unusually rich in contract documentation; the top-level inline wrappers are thin facades over a stateful `ValueMapper` instance with hidden `pImpl`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoadStoreVectorizer.h`
- Purpose: declares the GPU-oriented load/store vectorizer pass in both new-PM and legacy-PM forms.
- Important symbols: `LoadStoreVectorizerPass::run`, `createLoadStoreVectorizerPass()`.
- Dependencies/config: only depends on `Function`, `FunctionAnalysisManager`, `PreservedAnalyses`, and legacy `Pass`.
- Integration role: pass registration boundary only; implementation and heuristics are elsewhere.
- Risks: header comment names `.cpp`, not `.h`, indicating a likely copied banner; not functionally harmful but easy to misread during code search.
- Study notes: minimal surface suggests this pass intentionally hides policy and helper types from clients.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopIdiomVectorize.h`
- Purpose: loop pass interface for vectorizing specific loop idioms, with configurable style.
- Important symbols: `LoopIdiomVectorizeStyle { Masked, Predicated }`, `LoopIdiomVectorizePass`, `ByteCompareVF`, `run`.
- Dependencies/config: uses loop-pass-manager APIs (`Loop`, `LoopAnalysisManager`, `LoopStandardAnalysisResults`, `LPMUpdater`).
- Integration role: targeted idiom recognizer/vectorizer rather than a general loop vectorizer; `ByteCompareVF` shows a built-in tuning point for byte-compare patterns.
- Risks: only one explicit tuning knob is exposed; callers must know whether masked vs predicated mode matches target capabilities or testing needs.
- Study notes: constructors make style/VF selection part of pass construction, so pipeline builders can specialize behavior without extra pass options objects.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorizationLegality.h`
- Purpose: declares the legality-analysis layer for loop vectorization, plus loop hint handling and late requirements tracking.
- Important symbols: `LoopVectorizeHints`, `LoopVectorizationRequirements`, `HistogramInfo`, `UncountableExitTrait`, `LoopVectorizationLegality` and its query APIs (`canVectorize`, `canVectorizeFPMath`, `isConsecutivePtr`, `isUniform`, `isMaskRequired`, reduction/induction accessors).
- Dependencies/config: large dependency surface across loop analysis, loop access analysis, scalar evolution, alias analysis, demanded bits, profile/BFI/TTI/TLI, and loop metadata helpers from `LoopUtils.h`.
- Integration role: gatekeeper for the main loop vectorizer; it computes legality facts consumed later by the cost model and vector IR generation.
- Risks: class maintains substantial mutable state (`Reductions`, `Inductions`, masked-op sets, histogram list, exiting-block classification). Reuse across loops without reset would be unsafe; correct behavior depends on many side analyses being in sync. Early-exit support is explicitly constrained and easy to get wrong if extended.
- Study notes: comments are especially valuable here; they document exact unsupported/partially supported cases such as uncountable early exits, FP reordering, and tail folding by masking.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/LoopVectorize.h`
- Purpose: public entry points for LLVM’s main loop vectorizer pass and its pass-level options/results.
- Important symbols: global flags `EnableLoopInterleaving`, `EnableLoopVectorization`; `LoopVectorizeOptions`; `LoopVectorizeResult`; `LoopVectorizePass`; `reportVectorizationFailure`; marker analysis `ShouldRunExtraVectorPasses`.
- Dependencies/config: function-level pass using many analyses held as member pointers (`SE`, `LI`, `TTI`, `DT`, `BFI`, `TLI`, `DB`, `AC`, `LAIs`, `ORE`, `PSI`, `AA`).
- Integration role: orchestrates legality, costing, and transformation for loops in a function; also bridges old PM via `runImpl`.
- Risks: member analyses are public and nullable, so internal setup order matters. The defaults in `LoopVectorizeOptions` are intentionally decoupled from command-line opt defaults, and the FIXME shows that historical compatibility is still affecting behavior.
- Study notes: the header documents the split between legacy LV and the VPlan-native path, which is useful context when reading related legality/cost-model code.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SLPVectorizer.h`
- Purpose: interface for the bottom-up SLP vectorizer pass and its internal per-function driver state.
- Important symbols: `SLPVectorizerPass`, helper typedefs (`StoreListMap`, `GEPListMap`, `InstSetVector`), public `run`/`runImpl`, and numerous private vectorization helpers.
- Dependencies/config: relies on scalar evolution, TTI, TLI, AA, loop info, dominator tree, assumption cache, demanded bits, and `OptimizationRemarkEmitter`.
- Integration role: function pass that scans BBs for vectorizable store/GEP chains, reductions, insert chains, compare chains, and general use-def trees.
- Risks: the pass object stores analysis pointers as mutable members; helper methods assume they are populated. Multiple specialized vectorization entry points imply complex control flow and heuristics hidden outside the header.
- Study notes: store/GEP maps keyed by base pointer suggest an access-pattern-first strategy before tree-building; `BoUpSLP` stays intentionally private to the `slpvectorizer` namespace.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Debug.h`
- Purpose: shared debug-tag definitions for Sandbox Vectorizer components.
- Important symbols: `DEBUG_TYPE "sandbox-vectorizer"`, `DEBUG_PREFIX "SBVec: "`.
- Dependencies/config: uses `llvm/Support/Debug.h`; macros affect `LLVM_DEBUG` logging in every includer.
- Integration role: keeps debug streams consistent across subcomponents.
- Risks: macro-based global effect; inclusion order matters if another header expects a different `DEBUG_TYPE`.
- Study notes: very small but ABI-neutral; useful when tracing debug output patterns.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.h`
- Purpose: declares the dependency graph used by the Sandbox Vectorizer scheduler, including explicit memory-dependence nodes and dynamic graph maintenance callbacks.
- Important symbols: `DGNode`, `MemDGNode`, `PredIterator`, `MemDGNodeIntervalBuilder`, `DependencyGraph`, `DGNodeID`, `DependencyType`.
- Dependencies/config: built on SandboxIR `Instruction`, `IntrinsicInst`, `Context` callbacks, LLVM AA (`BatchAAResults`), and generic `Interval`.
- Integration role: canonical scheduling/legality substrate for Sandbox Vectorizer; it tracks def-use plus memory/ordering dependencies and updates itself as SandboxIR mutates.
- Risks: callback-driven incremental maintenance is subtle; moves/erases/set-use operations must keep node chains and unscheduled-successor counts coherent. Memory dependencies are partially implicit/partially explicit, and some control/other dependencies are treated specially.
- Study notes: `DGNode::isMemDepNodeCandidate` is a key filter; the graph distinguishes memory-affecting instructions from regular nodes to save memory while still modeling alias/order constraints.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/InstrMaps.h`
- Purpose: tracks mapping between original scalar SandboxIR values and vectorization `Action`s.
- Important symbols: `Action`, `InstrMaps`, `OrigToVectorMap`, `VectorToOrigLaneMap`, `registerVector`, `getVectorForOrig`, `getOrigLane`.
- Dependencies/config: depends on `LegalityResult`, SandboxIR `Value`, and `VecUtils::getNumLanes`.
- Integration role: enables reuse/unpacking decisions during recursive vectorization, especially diamond-reuse cases where existing vectorized values can satisfy later bundles.
- Risks: `registerVector` asserts one original maps to only one vector action; that is a simplifying invariant that may constrain future transformations. `Action` stores raw pointers to operand actions and legality results, so lifetime ownership must stay external.
- Study notes: `UserBndl` and `Depth` in `Action` suggest the vectorizer records both producer bundle and the user context that demanded it.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Interval.h`
- Purpose: generic ordered-interval abstraction used for instructions and memory DG nodes.
- Important symbols: `IntervalIterator`, `Interval<T>`, set-like operations `intersection`, `operator-`, `getUnionInterval`, and instruction-specific `notifyMoveInstr`.
- Dependencies/config: requires `T` to implement `getPrevNode`, `getNextNode`, and `comesBefore`; explicitly instantiated for `sandboxir::Instruction`.
- Integration role: shared utility for dependency graph coverage, memory-node spans, and region-like scheduling ranges.
- Risks: debug-time assertions enforce interval invariants; `notifyMoveInstr` is only SFINAE-enabled for `Instruction`, so misuse on other `T` is prevented but behavior is asymmetric across types.
- Study notes: intervals are contiguous in program order, not arbitrary sets; callers needing sparse subsets must manage that separately.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Legality.h`
- Purpose: legality analysis framework for Sandbox Vectorizer bundles, including outcome types and reuse/pack/widen descriptions.
- Important symbols: `ShuffleMask`, `LegalityResultID`, `ResultReason`, `LegalityResult` subclasses (`Widen`, `Pack`, `DiamondReuse`, `DiamondReuseWithShuffle`, `DiamondReuseMultiInput`), `CollectDescr`, `LegalityAnalysis`.
- Dependencies/config: uses `Scheduler`, `InstrMaps`, `ScalarEvolution`, `DataLayout`, and AA/Context via the embedded scheduler.
- Integration role: decides whether a candidate bundle should be widened, packed, or satisfied by reusing existing vectors; feeds `BottomUpVec`.
- Risks: result objects are owned by `LegalityAnalysis::ResultPool`; consumers must not outlive the analysis. There are many failure reasons, but only some are structural vs temporary scheduling failures.
- Study notes: the design separates “not legal to widen” from “still useful to pack”; `DiamondReuseMultiInput` plus `CollectDescr` model nontrivial reconstruction from existing vectors/scalars.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.h`
- Purpose: region pass implementing a simple bottom-up SandboxIR vectorizer seeded by an auxiliary slice.
- Important symbols: `BottomUpVec`, `vectorizeRec`, `emitVectors`, `tryVectorize`, `createVectorInstr`, `createShuffle`, `createPack`, `tryEraseDeadInstrs`, nested `ActionsVector`.
- Dependencies/config: consumes `InstrMaps`, `LegalityAnalysis`, region/analysis APIs, and SandboxIR values/instructions.
- Integration role: core code-generation pass in the sandbox pipeline; it walks upward from seeds, records vectorization actions, emits vectors/unpacks, and marks dead scalar code.
- Risks: comments explicitly state no profitability gating here; acceptance is deferred to later transaction/cost passes. Dead-instruction cleanup is opportunistic and may depend on external users being fully rewired.
- Study notes: `BottomUpInvocationCnt` and `DebugBndlCnt` indicate built-in debugging/force-stop support for miscompile isolation.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/LoadStoreVec.h`
- Purpose: region pass specialized for short store/load chain vectorization, including mixed-type cases.
- Important symbols: `LoadStoreVec`, `canVectorize`, `tryEraseDeadInstrs`.
- Dependencies/config: needs `DataLayout`, `Scheduler`, SandboxIR `Type`, `Instruction`, and region analyses.
- Integration role: narrower, likely faster/simpler vectorization path than generic bottom-up recursion.
- Risks: legality returns `std::optional<Type *>`, so callers must distinguish “unsupported” from “supported with specific vector type”; mixed-type vectorization increases bit-layout sensitivity.
- Study notes: ending include guard comment names `STRUCTINITVEC`, which looks stale and could confuse maintenance.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/NullPass.h`
- Purpose: no-op region pass for testing pipelines.
- Important symbols: `NullPass::runOnRegion` returning `false`.
- Dependencies/config: only SandboxIR `Pass`.
- Integration role: placeholder pass for pass-manager tests or pipeline scaffolding.
- Risks: none beyond accidental inclusion in production pipelines.
- Study notes: name string is `"null"`, useful when decoding textual pipeline output.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/PackReuse.h`
- Purpose: region pass intended to deduplicate pack patterns after vectorization.
- Important symbols: `PackReuse`, `Change`.
- Dependencies/config: depends on SandboxIR region/pass infrastructure.
- Integration role: post-processing cleanup to reduce duplicated pack cost before profitability decisions.
- Risks: only the interface is visible; correctness depends on being able to prove semantic equivalence of reused packs.
- Study notes: comment explains motivation clearly: duplicate packs can skew cost models even if later canonical passes would clean them up.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/PrintInstructionCount.h`
- Purpose: debugging/test region pass that prints region instruction count.
- Important symbols: `PrintInstructionCount`, `runOnRegion`, `outs() << "InstructionCount: ..."`.
- Dependencies/config: SandboxIR region/pass APIs and stream output.
- Integration role: pipeline observability while optimization passes are incomplete.
- Risks: constructor registers pass name `"null"` instead of a descriptive name, which may be accidental and can mislabel pipelines/tests.
- Study notes: this is a concrete example of region passes using direct side effects rather than IR mutation.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/PrintRegion.h`
- Purpose: debug/test region pass that dumps the region.
- Important symbols: `PrintRegion`, debug-only `R` printing, fallback message in non-debug builds.
- Dependencies/config: SandboxIR region/pass APIs; output depends on `NDEBUG`.
- Integration role: inspection aid for textual pipelines and lit tests.
- Risks: behavior differs materially between debug and release builds, so tests depending on dump content must be configuration-aware.
- Study notes: name string `"print-region"` is stable and more descriptive than some sibling test passes.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/RegionsFromBBs.h`
- Purpose: SandboxIR function pass that creates one region per basic block and runs a nested region-pass pipeline.
- Important symbols: `RegionsFromBBs`, embedded `RegionPassManager RPM`, constructor `(Pipeline, AuxArg)`, `printPipeline`.
- Dependencies/config: uses textual pipeline construction and pass-manager composition.
- Integration role: harness for running region passes in isolation without needing prior seed/metadata discovery.
- Risks: one-region-per-BB is an artificial partitioning that may hide cross-BB constraints and profitability effects.
- Study notes: good entry point for testing individual region passes in controlled contexts.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/RegionsFromMetadata.h`
- Purpose: function pass that builds regions from IR metadata, then runs a region-pass pipeline.
- Important symbols: `RegionsFromMetadata`, `RPM`, constructor `(Pipeline, AuxArg)`, `printPipeline`.
- Dependencies/config: same nested pass-manager model as `RegionsFromBBs`, but metadata-driven.
- Integration role: test/integration harness for feeding pre-marked regions to sandbox vectorizer components.
- Risks: correctness depends on metadata schema elsewhere; this header exposes no validation contract.
- Study notes: complements `RegionsFromBBs` by making region formation externally programmable through IR annotations.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/SeedCollection.h`
- Purpose: function pass that collects vectorization seeds, slices them into chunks, creates regions with seed auxiliaries, and runs a region-pass pipeline.
- Important symbols: `SeedCollection`, `RPM`, `DiffTypesArgStr`, `AllowDiffTypes`.
- Dependencies/config: relies on textual aux arg parsing; `enable-diff-types` toggles heterogeneous-type seed collection.
- Integration role: main front-end from plain function IR into seed-driven sandbox vectorization regions.
- Risks: compilation-time is sensitive to number of seed groups/slices; mixed-type mode broadens search space and correctness complexity.
- Study notes: this is the bridge between `SeedCollector` data structures and downstream region passes such as `BottomUpVec`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionAcceptOrRevert.h`
- Purpose: final region pass that decides whether to keep or roll back SandboxIR changes based on region cost.
- Important symbols: `TransactionAcceptOrRevert`.
- Dependencies/config: relies on region transaction tracking in `Context`; detailed policy is in implementation not shown here.
- Integration role: profitability gate for speculative region vectorization.
- Risks: because earlier passes mutate transactionally, any bug here affects both optimization quality and IR consistency.
- Study notes: pairs naturally with `RegionWithScore`/`ScoreBoard`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionAlwaysAccept.h`
- Purpose: testing region pass that always commits SandboxIR transaction state.
- Important symbols: `TransactionAlwaysAccept`, `Tracker.accept()`, return based on `Tracker.empty()`.
- Dependencies/config: uses region context tracker directly.
- Integration role: deterministic acceptance mode for tests that want emitted vector IR regardless of cost.
- Risks: bypasses profitability and could mask bad transforms in non-test use.
- Study notes: return value reflects whether there were pending changes, not whether commit was “beneficial”.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionAlwaysRevert.h`
- Purpose: testing region pass that always rolls back SandboxIR transaction state.
- Important symbols: `TransactionAlwaysRevert`, `Tracker.revert()`.
- Dependencies/config: direct use of region context tracker.
- Integration role: negative-control/testing utility for transactional machinery.
- Risks: like `AlwaysAccept`, inappropriate in real optimization pipelines.
- Study notes: symmetrical with `TransactionAlwaysAccept`; useful for verifying pass side effects are fully transactional.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionSave.h`
- Purpose: region pass that snapshots current SandboxIR transaction state.
- Important symbols: `TransactionSave`.
- Dependencies/config: region/context transaction support.
- Integration role: pipeline stage for delimiting speculative optimization windows.
- Risks: correctness depends on balanced save/accept/revert sequencing elsewhere.
- Study notes: minimal interface, but important for understanding sandbox pass pipelines as transactional rather than immediately destructive.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/RegionWithScore.h`
- Purpose: region subtype that tracks instruction-cost deltas for added/removed instructions.
- Important symbols: `ScoreBoard`, `RegionWithScore`, `getCost`, `add`, `remove`, `getBeforeCost`, `getAfterCost`, `createRegionsFromMD`.
- Dependencies/config: uses `TargetTransformInfo` with fixed `TCK_RecipThroughput` cost kind.
- Integration role: cost-accounting substrate for accept/reject transaction passes.
- Risks: cost model only tracks added/removed instructions, not broader structural effects; accuracy depends on TTI fidelity. `remove()` must be called before actual region removal to preserve cost accounting.
- Study notes: overrides `Region::add/remove`, so callers using `addRaw` bypass score tracking intentionally.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.h`
- Purpose: top-level new-PM function pass for the Sandbox Vectorizer.
- Important symbols: `SandboxVectorizerPass`, member analyses (`TTI`, `AA`, `SE`), pass-scope `Context`, pass-scope `FunctionPassManager FPM`, `allowFile`, `runImpl`, out-of-line special members.
- Dependencies/config: depends on SandboxIR context/pass manager and standard function analyses.
- Integration role: orchestrates an internal SandboxIR pipeline over selected functions/files.
- Risks: pass stores mutable pipeline/context state across runs; lifetime comments show this is required for callback registration but increases statefulness. `allowFile` indicates source-file filtering logic external to IR semantics.
- Study notes: comments explain an ABI/build workaround for shared-library builds; that is relevant if debugging linkage issues around SandboxIR passes.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerIR.h`
- Purpose: defines Sandbox Vectorizer-specific SandboxIR extensions, currently `PackInst` and `SBVecContext`.
- Important symbols: `PackInst`, `SBVecContext`, `PackInst::create`, `SBVecContext::createPackInst`.
- Dependencies/config: extends SandboxIR `Instruction`/`Context`; many virtual methods in `PackInst` are stubbed with `llvm_unreachable`.
- Integration role: introduces a synthetic IR node representing pack operations in the sandbox layer.
- Risks: `PackInst` is intentionally incomplete here; any path invoking generic operand/use/LLVM-instruction queries on it would crash. This makes the type powerful but fragile until fully implemented.
- Study notes: `PackInst` wraps one or more underlying LLVM instructions conceptually, but visible APIs only expose creation and RTTI hooks.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerIRValues.def`
- Purpose: `.def` file registering Sandbox Vectorizer IR instruction/value kinds.
- Important symbols: `DEF_INSTR(Pack, OP(Pack), PackInst)` plus macro scaffolding/auto-undef behavior.
- Dependencies/config: consumed by generated or macro-driven enum/class tables elsewhere; inclusion protocol is controlled by `DEF_DISABLE_AUTO_UNDEF`.
- Integration role: single source of truth for the custom `Pack` instruction ID.
- Risks: macro include discipline matters; wrong include ordering or missing macro definitions can silently generate bad declarations.
- Study notes: only one custom instruction is currently declared, showing the IR extension surface is still small.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerPassBuilder.h`
- Purpose: factory helpers for constructing Sandbox Vectorizer function/region passes from textual names/args.
- Important symbols: `SandboxVectorizerPassBuilder::createFunctionPass`, `createRegionPass`.
- Dependencies/config: pass creation is string-driven (`Name`, `Args`, `AuxArg`).
- Integration role: centralizes pass-pipeline parsing/building for sub-pipeline-capable sandbox passes.
- Risks: stringly-typed construction means typo handling and validation are important, but not visible here.
- Study notes: this header is key if tracing how textual pipeline options become concrete `FunctionPass`/`RegionPass` instances.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Scheduler.h`
- Purpose: bottom-up list scheduler used both for legality checking and for reordering instructions to make vectorization possible.
- Important symbols: `PriorityCmp`, `ReadyListContainer`, `SchedBundle`, `Scheduler`, `SchedulerInternalsAttorney`, `trySchedule`, `trimSchedule`, `scheduleAndUpdateReadyList`.
- Dependencies/config: built on `DependencyGraph`, SandboxIR `Context` callbacks, and AA.
- Integration role: core mechanism behind “can these instructions be scheduled together?” queries in legality, and behind actual clustering/reordering when vectorizing.
- Risks: scheduler state is complex and mutable (`ReadyList`, DAG, bundle map, schedule top iterator, callbacks). Temporary scheduling, rescheduling, and bundle ownership all create opportunities for stale pointers or inconsistent counts if invariants break.
- Study notes: control/other dependencies are not fully represented in the DAG and are compensated for in the ready list; that split is an important design choice.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SeedCollector.h`
- Purpose: collects and groups candidate load/store “seed” instructions for sandbox vectorization.
- Important symbols: `SeedBundle`, `MemSeedBundle`, `StoreSeedBundle`, `LoadSeedBundle`, `SeedContainer`, `SeedCollector`, `getSlice`, `erase`.
- Dependencies/config: uses `ScalarEvolution`, SandboxIR `Utils`, bit tracking via `BitVector`, and `Context` erase callbacks.
- Integration role: front-end discovery layer feeding `SeedCollection` and bottom-up vectorization with ordered, sliceable candidate bundles.
- Risks: “erase” is mostly logical (mark used) rather than structural, so clients must respect used-lane state. Bundle grouping by `(pointer, type, opcode)` plus size limiting trades quality for compile-time and may miss profitable cross-group combinations.
- Study notes: `AllowDiffTypes` alters keying behavior, and `getSlice` explicitly caps total bit width and can enforce power-of-2 widths.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/VecUtils.h`
- Purpose: convenience utilities for Sandbox Vectorizer type/lane/address computations, pack matching, and unpacking.
- Important symbols: `DenseMapInfo<SmallVector<Value *>>`, `VecUtils::{getNumElements,getElementType,areConsecutive,getNumLanes,getWideType,getCombinedVectorTypeFor,getLowest,getLastPHIOrSelf,tryGetCommonScalarType,getFloorPowerOf2,matchPack,unpack,enumerateLanes}`.
- Dependencies/config: depends on `ScalarEvolution`, `DataLayout`, SandboxIR `Utils`, and LLVM vector/scalar IR types.
- Integration role: shared low-level helpers used across seed collection, legality, pack reuse, and code emission.
- Risks: many helpers assert fixed-width vectors and reject scalable vectors; mixed scalar/vector bundles are supported in some APIs but not all. `matchPack` recognizes only simple canonical insertelement chains.
- Study notes: `getCombinedVectorTypeFor` is notable because it permits heterogeneous integer element sizes by collapsing to the smallest element type and total bit width.

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/VectorCombine.h`
- Purpose: declares a function pass for optimizing scalar/vector interaction patterns using cost models.
- Important symbols: `VectorCombinePass`, `TryEarlyFoldsOnly`, `run`.
- Dependencies/config: function new-PM pass; the boolean option splits “early folds only” from transforms that introduce new vector ops.
- Integration role: complementary cleanup/formation pass outside loop/SLP vectorization.
- Risks: the single option changes pass scope materially; callers must decide whether later vector creation is acceptable in their pipeline phase.
- Study notes: header description emphasizes nontraditional vector transforms, so this pass likely catches profitability gaps left by loop/SLP passes.

## `sources/llvm-project/llvm/include/llvm/WindowsDriver/MSVCPaths.h`
- Purpose: declarations for discovering MSVC toolchains and Windows SDK layout details.
- Important symbols: `SubDirectoryType`, `ToolsetLayout`, architecture-to-subdir helpers, `getSubDirectoryPath`, `useUniversalCRT`, `getWindowsSDKDir`, `getUniversalCRTSdkDir`, `findVCToolChainVia*`.
- Dependencies/config: depends on `Triple::ArchType`, VFS, optional command-line/environment inputs, and mutable output strings/versions.
- Integration role: path-discovery utility used by Windows driver/toolchain setup code.
- Risks: multiple discovery paths (command line, environment, Setup Config, registry) imply precedence complexity. API returns mostly `bool` plus out-params, so failure causes are opaque at this layer.
- Study notes: `ToolsetLayout` encodes concrete historical layout differences (`OlderVS`, `VS2017OrNewer`, `DevDivInternal`), which is central to how path assembly works.

## `sources/llvm-project/llvm/include/llvm/WindowsDriver/MSVCSetupApi.h`
- Purpose: imported COM interface declarations for Microsoft Visual Studio Setup Configuration APIs.
- Important symbols: `InstanceState`, COM interfaces `ISetupInstance`, `ISetupInstance2`, `IEnumSetupInstances`, `ISetupConfiguration`, `ISetupConfiguration2`, `ISetupPackageReference`, `ISetupHelper`, class `SetupConfiguration`, function `GetSetupConfiguration`.
- Dependencies/config: Windows COM ABI types/macros (`IUnknown`, `BSTR`, `HRESULT`, `STDMETHOD`, UUIDs, SAFEARRAYs). Clang diagnostic push/pop hides `-Wnon-virtual-dtor`.
- Integration role: low-level ABI bridge used by LLVM’s Windows toolchain discovery code when querying installed VS instances.
- Risks: this is ABI-sensitive imported interface code; signature or UUID mistakes would break runtime COM interaction. Not LLVM-style C++; it mirrors external Microsoft contracts.
- Study notes: comments and copyright show this file is vendored API surface, not internally designed LLVM abstraction.

## `sources/llvm-project/llvm/include/llvm/WindowsManifest/WindowsManifestMerger.h`
- Purpose: public API for merging Windows `.manifest` XML files.
- Important symbols: `windows_manifest::isAvailable`, `WindowsManifestError`, `WindowsManifestMerger`, `merge`, `getMergedManifest`.
- Dependencies/config: uses LLVM `Error`/`ErrorInfo`, `MemoryBuffer`, and hidden pImpl `WindowsManifestMergerImpl`.
- Integration role: utility layer for Windows linking/resource workflows that need mt.exe-compatible manifest merging behavior.
- Risks: merge semantics are intentionally subtle and external-tool-compatible; only opaque error text is exposed here. Empty-manifest behavior is special (`uninitialized vector`/null buffer).
- Study notes: heavy comment explains that behavior was reverse-engineered from `mt.exe`, so compatibility likely matters more than elegance.

## `sources/llvm-project/llvm/include/llvm/WindowsResource/ResourceProcessor.h`
- Purpose: interface for processing Windows resource scripts/data with defines/includes and writing output.
- Important symbols: `WindowsResourceProcessor`, `addDefine`, `addInclude`, `setVerbose`, `setNullAtEnd`, `process`.
- Dependencies/config: stores include paths and preprocessor defines; `process` consumes input text and writes to a `raw_fd_ostream`.
- Integration role: front-end driver/helper for resource compilation workflows.
- Risks: constructor does not initialize `IsVerbose`/`AppendNull` in-class in the visible code, so correctness depends on out-of-line default initialization or usage before explicit setters; that is a real header-visible risk.
- Study notes: output ownership is transferred as `unique_ptr<raw_fd_ostream>`, making stream lifetime explicit.

## `sources/llvm-project/llvm/include/llvm/WindowsResource/ResourceScriptToken.h`
- Purpose: token representation for Windows `.rc` script parsing.
- Important symbols: `RCToken`, `RCToken::Kind`, `intValue`, `isLongInt`, `value`, `kind`, `isBinaryOp`.
- Dependencies/config: token kinds are macro-generated from `ResourceScriptTokenList.h`; token stores a non-owning `StringRef`.
- Integration role: lexical layer feeding resource-script parsing/evaluation.
- Risks: token value lifetime is external; comments explicitly warn backing storage must not be freed/reallocated. Consumers must distinguish textual representation from parsed integer semantics.
- Study notes: `isBinaryOp` suggests later parser stages evaluate expressions, not just declarative syntax.

## `sources/llvm-project/llvm/include/llvm/WindowsResource/ResourceScriptTokenList.h`
- Purpose: master token list for resource-script lexing via macro expansion.
- Important symbols: long tokens `Invalid`, `Int`, `String`, `Identifier`; short tokens for braces, comma, arithmetic/bitwise ops, parens.
- Dependencies/config: consumed by headers/sources defining `TOKEN`/`SHORT_TOKEN`.
- Integration role: single list driving token enum generation and probably lexer/parser tables.
- Risks: comments note `{`/`}` can also be spelled `BEGIN`/`END`; that aliasing is semantic, not represented directly in this file.
- Study notes: this file is schema-like rather than executable logic; changes here alter token ABI/order in generated enums.

## `sources/llvm-project/llvm/include/llvm/XRay/BlockIndexer.h`
- Purpose: `RecordVisitor` that groups FDR records into per-process/per-thread blocks.
- Important symbols: `BlockIndexer`, nested `Block`, `Index`, `CurrentBlock`, `flush`, visitor overloads for all record types.
- Dependencies/config: depends on XRay FDR record model and LLVM `DenseMap`.
- Integration role: structural post-processing pass over decoded FDR logs before printing/analysis.
- Risks: stores raw `WallclockRecord *` and `Record *` pointers inside blocks, so lifetime must be guaranteed by upstream record storage. Grouping logic depends on correct visitor sequencing and explicit `flush()`.
- Study notes: key type is `(ProcessID, ThreadID)`, so blocks are partitioned by both dimensions, not just thread.

## `sources/llvm-project/llvm/include/llvm/XRay/BlockPrinter.h`
- Purpose: `RecordVisitor` that pretty-prints one FDR block in a human-oriented format.
- Important symbols: `BlockPrinter`, internal `State` enum, `reset`, visitor overloads.
- Dependencies/config: uses `raw_ostream`, `RecordPrinter`, and FDR record types.
- Integration role: presentation layer after record grouping/verification.
- Risks: formatting behavior is stateful; callers should `reset()` between blocks to avoid cross-block formatting errors.
- Study notes: state machine distinguishes preamble/metadata/function/arg/custom-event phases, implying output format depends on legal record ordering.

## `sources/llvm-project/llvm/include/llvm/XRay/BlockVerifier.h`
- Purpose: `RecordVisitor` that validates FDR block record sequences against expected format transitions.
- Important symbols: `BlockVerifier`, `State` enum, `CurrentRecord`, `transition`, `verify`, `reset`.
- Dependencies/config: uses FDR record model and LLVM `Error`.
- Integration role: validation layer before expansion/printing/indexing.
- Risks: correctness is entirely driven by the transition table implemented elsewhere; callers need to invoke `verify()` after visiting records, not just rely on per-visit errors.
- Study notes: `State` values are deliberately index-sized, suggesting transition tables/arrays in the implementation.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRLogBuilder.h`
- Purpose: small utility for constructing in-memory sequences of FDR records for tests or ad hoc generation.
- Important symbols: `LogBuilder`, templated `add<R>(...)`, `consume`.
- Dependencies/config: owns `std::vector<std::unique_ptr<Record>>`.
- Integration role: ergonomic test fixture builder for XRay FDR pipelines.
- Risks: no validation is performed; callers can build nonsensical record sequences.
- Study notes: fluent API supports chaining and mirrors examples in comments.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecordConsumer.h`
- Purpose: consumer-side abstractions for receiving decoded FDR `Record`s.
- Important symbols: abstract `RecordConsumer`, `LogBuilderConsumer`, `PipelineConsumer`.
- Dependencies/config: uses `RecordVisitor` pipeline semantics and unique ownership of `Record`.
- Integration role: sink side of producer/consumer pipelines; either accumulates records or fans them out to visitors.
- Risks: `PipelineConsumer` consumes a `unique_ptr<Record>` but only stores raw visitor pointers, so visitor lifetime is external. Order of visitors is semantically significant.
- Study notes: this header is the glue between record production and visitor-based analysis.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecordProducer.h`
- Purpose: producer-side abstractions for yielding FDR records, with a file-backed implementation.
- Important symbols: abstract `RecordProducer`, `FileBasedRecordProducer`, `findNextBufferExtent`, `produce`.
- Dependencies/config: relies on `XRayFileHeader`, `DataExtractor`, mutable offset pointer, and current-buffer byte tracking.
- Integration role: source side of XRay FDR decoding pipelines.
- Risks: producer API promises either `Error` or non-null record; buffer-byte and offset tracking must stay consistent across partial reads. File parsing depends on log version/header semantics outside this header.
- Study notes: the file-backed producer speculatively searches for `BufferExtents` records to resynchronize with log structure.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRRecords.h`
- Purpose: core type system for XRay Flight Data Recorder records, visitors, and record initialization from binary data.
- Important symbols: base `Record`, `MetadataRecord`, concrete metadata record classes (`BufferExtents`, `WallclockRecord`, `NewCPUIDRecord`, `TSCWrapRecord`, `CustomEventRecord`, `CustomEventRecordV5`, `TypedEventRecord`, `CallArgRecord`, `PIDRecord`, `NewBufferRecord`, `EndBufferRecord`), `FunctionRecord`, `RecordVisitor`, `RecordInitializer`.
- Dependencies/config: depends on `DataExtractor`, `Error`, `XRayRecord` enums/types, RTTI-style `classof`, and explicit record kind enums.
- Integration role: central ABI/data model for all XRay FDR reading, validation, printing, expansion, and writing.
- Risks: many classes expose internal parse fields as fixed-size integers, so binary-layout interpretation must be exact. `TypedEventRecord` constructor does not initialize `EventType` in the visible initializer list even though the field exists; that stands out as a header-visible defect risk.
- Study notes: `RecordInitializer` is itself a visitor, meaning parse logic is implemented by visiting pre-typed empty record instances and filling them from a `DataExtractor`.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRTraceExpander.h`
- Purpose: `RecordVisitor` that reconstructs `XRayRecord` entries from streamed FDR records.
- Important symbols: `TraceExpander`, callback `function_ref<void(const XRayRecord &)>`, state fields (`PID`, `TID`, `BaseTSC`, `CPUId`, `LogVersion`, `BuildingRecord`, `IgnoringRecords`), `flush`.
- Dependencies/config: depends on FDR record model and `XRayRecord`.
- Integration role: semantic expansion layer from compact FDR encoding to generic XRay trace records.
- Risks: stateful streaming design requires `flush()` after the last record to emit the final pending record. Incorrect handling of `IgnoringRecords` or log-version differences could silently drop data.
- Study notes: this class bridges metadata and function records into fully populated trace events via incremental state accumulation.

## `sources/llvm-project/llvm/include/llvm/XRay/FDRTraceWriter.h`
- Purpose: `RecordVisitor` that serializes FDR record objects back into binary FDR trace format.
- Important symbols: `FDRTraceWriter`, constructor `(raw_ostream&, XRayFileHeader)`, visitor overloads, internal endian `Writer`.
- Dependencies/config: depends on endian stream support and XRay header/record types.
- Integration role: inverse of decoding/initialization utilities; useful for tests and synthetic trace generation.
- Risks: comments explicitly say no validation is performed, so invalid record sequences can be written.
- Study notes: good complement to `FDRLogBuilder` when round-tripping tests need a real binary stream.

## `sources/llvm-project/llvm/include/llvm/XRay/FileHeaderReader.h`
- Purpose: declaration for reading an XRay binary-format file header from a `DataExtractor`.
- Important symbols: `readBinaryFormatHeader`.
- Dependencies/config: `DataExtractor`, `Expected<XRayFileHeader>`, mutable offset pointer.
- Integration role: first parsing step before FDR record production.
- Risks: single-function API means all header-version and bounds-check behavior is hidden elsewhere; callers must manage the offset pointer correctly.
- Study notes: compact but foundational; every file-backed XRay trace reader depends on this boundary succeeding first.
