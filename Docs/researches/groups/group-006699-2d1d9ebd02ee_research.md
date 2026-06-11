## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/DependencyGraph.cpp`
- Purpose: implements SandboxVectorizer’s dependency DAG maintenance, including predecessor iteration, memory-dependence chain construction, alias-based dep checks, and incremental updates for IR edits.
- Important symbols: `PredIterator` merges def-use operands with `MemDGNode::MemPreds`; `DGNode::setSchedBundle`/destructor keep bundle membership consistent; `MemDGNodeIntervalBuilder` maps `Interval<Instruction>` to memory-node subranges; `DependencyGraph::extend`, `scanAndAddDeps`, `setDefUseUnscheduledSuccs`, and the `notify*` callbacks are the core mutators.
- Dependencies/configuration: relies on SandboxIR `Instruction` ordering (`comesBefore`, `getNextNode`, `getPrevNode`), `Utils::memoryLocationGetOrNone`, `aliasAnalysisGetModRefInfo`, `BatchAA`, `Interval`, and scheduler-facing node state such as `UnscheduledSuccs`/`Scheduled`.
- Integration role: this is the scheduler’s backing graph; it models def-use edges cheaply, adds memory edges only for `MemDGNode`s, and reacts to instruction creation/move/erase/use-rewrite so scheduling legality can survive transformations.
- Risks/study notes: many paths are intentionally limited to same-BB motion and partial interval extension; control deps from PHIs/terminators are omitted from the DAG and deferred to scheduler ordering; ordered memory ops conservatively force `ModRef`; several TODOs call out compile-time and legality gaps, so this file is central for correctness/perf tradeoffs.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/InstrMaps.cpp`
- Purpose: debug-only printing for vectorization action/mapping state.
- Important symbols: `Action::print` emits legality result, recursion depth, bundle, and user bundle; `InstrMaps::dump` delegates to `print`.
- Dependencies/configuration: depends on `LegalityResult` formatting and LLVM debug streams; all functionality is under `#ifndef NDEBUG`.
- Integration role: diagnostic support for bottom-up vectorization and legality exploration rather than transformation logic.
- Risks/study notes: no runtime behavior in release builds; useful mainly when tracing `BottomUpVec` action trees.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Interval.cpp`
- Purpose: provides out-of-line `Interval<T>` template logic and explicit instantiations for instruction and memory-node intervals.
- Important symbols: `Interval<T>::disjoint` checks ordering via `comesBefore`; debug-only `print`/`dump` show top/bottom endpoints.
- Dependencies/configuration: instantiated for `Instruction` and `MemDGNode`; depends on comparable ordering between interval endpoints.
- Integration role: shared range abstraction used by dependency-graph extension, memory-chain scans, and scheduler reset/refill logic.
- Risks/study notes: semantics assume a linear instruction/node order; only explicit instantiations visible here are `Instruction` and `MemDGNode`.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Legality.cpp`
- Purpose: decides whether a bundle should be widened, packed, or reused from existing vectors, and records why.
- Important symbols: `LegalityAnalysis::notVectorizableBasedOnOpcodesAndTypes` enforces opcode/type/flag/consecutiveness constraints; `getHowToCollectValues` inspects `InstrMaps` for reuse opportunities; `canVectorize` returns `Widen`, `Pack`, `DiamondReuse`, `DiamondReuseWithShuffle`, or `DiamondReuseMultiInput`; `clear` resets scheduler/maps.
- Dependencies/configuration: uses SandboxIR type helpers (`Utils`, `VecUtils`), `Scheduler::trySchedule`, `ScalarEvolution`, `DataLayout`, and `InstrMaps` for existing vector provenance.
- Integration role: this is the policy gate in front of `BottomUpVec`; it determines whether recursion can widen through operands or must materialize packs/shuffles.
- Risks/study notes: many opcodes are still `Unimplemented` or `Infeasible`; flags must match exactly today; select conditions must lane-match; load/store legality currently depends on simple consecutiveness plus scheduler feasibility.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.cpp`
- Purpose: implements the main recursive bottom-up vectorization region pass.
- Important symbols: debug knobs `sbvec-always-verify`, `sbvec-stop-at`, `sbvec-stop-bndl`; `createVectorInstr` builds widened IR for supported opcodes; `vectorizeRec` builds a post-order `Action` tree from legality results; `emitVectors` materializes vectors/packs/shuffles/unpacks; `tryEraseDeadInstrs` removes dead scalar remnants.
- Dependencies/configuration: depends on `LegalityAnalysis`, `InstrMaps`, `VecUtils`, SandboxIR instruction builders, and LLVM verification in debug mode; insertion points are computed from lowest instructions/PHIs in a BB.
- Integration role: consumes a seed slice (`Region::getAux()`), recursively widens producer bundles where legal, and preserves external scalar uses by emitting unpack/extract sequences.
- Risks/study notes: supported opcode set is selective; vector load/store alignment is copied or left minimal elsewhere; many TODOs note missing debug-info propagation, better placement, and broader opcode support; dead-instruction cleanup only removes candidates with zero uses after vector emission.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/LoadStoreVec.cpp`
- Purpose: vectorizes short store chains directly, optionally folding load chains or constant operands into a vector store.
- Important symbols: `canVectorize` checks same-BB, uniqueness, float/integer homogeneity, scheduler feasibility, and combined vector type; `runOnRegion` recognizes consecutive stores, then either emits a vector load plus vector store or a constant vector plus vector store; `tryEraseDeadInstrs` removes replaced loads/stores and now-dead pointer instructions.
- Dependencies/configuration: uses `LegalityAnalysis` helpers, `Scheduler`, `VecUtils::areConsecutive`, `ScalarEvolution`, and `DataLayout`; hardcodes `Align(1)` for generated vector loads/stores.
- Integration role: complementary fast path after bottom-up vectorization in the default pipeline, focused on memory chains rather than arbitrary expression trees.
- Risks/study notes: currently limited to same-BB cases, load-only non-constant operands, and no external load uses; alignment is TODO-quality; mixed constant/load bundles are rejected.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/PackReuse.cpp`
- Purpose: deduplicates identical pack instruction sequences within a region.
- Important symbols: `runOnRegion` uses `VecUtils::matchPack`, groups packs by `(BasicBlock*, ordered operands)`, sorts by program order, rewires duplicate users to the first pack, then erases redundant pack instructions bottom-up.
- Dependencies/configuration: depends on pack-pattern matching in `VecUtils`; reuse is intentionally scoped per basic block.
- Integration role: cleanup/canonicalization pass that reduces repeated pack materialization after other vectorization steps.
- Risks/study notes: only the first instruction of the duplicate pack has its uses replaced explicitly; correctness assumes matched pack sequences are structurally interchangeable and dead after RAUW.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/PassRegistry.def`
- Purpose: X-macro registry for SandboxVectorizer function and region passes.
- Important symbols: `REGION_PASS` entries include `pack-reuse`, transaction passes, `bottom-up-vec`, and `load-store-vec`; `FUNCTION_PASS_WITH_PARAMS` entries include `seed-collection`, `regions-from-bbs`, and `regions-from-metadata`.
- Dependencies/configuration: intended for inclusion by pass-builder code; no include guard by design.
- Integration role: single source of truth for pass-name to class mapping in `SandboxVectorizerPassBuilder`.
- Risks/study notes: registry distinguishes region passes from function passes with params; adding a pass requires matching builder support.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/RegionsFromBBs.cpp`
- Purpose: test/helper function pass that turns each basic block into a region and runs a configured region-pass pipeline on it.
- Important symbols: constructor wires `RPM` using `SandboxVectorizerPassBuilder::createRegionPass`; `runOnFunction` creates one `RegionWithScore` per BB, adds all instructions, then runs the region pipeline.
- Dependencies/configuration: depends on `RegionWithScore` and the pass builder; constructor accepts a pipeline string and unused aux arg.
- Integration role: harness for exercising region passes without seed collection or metadata-defined regions.
- Risks/study notes: returns `false` unconditionally, so it is not intended as a transformation-reporting driver.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/RegionsFromMetadata.cpp`
- Purpose: builds regions from metadata and runs a configured region-pass pipeline over them.
- Important symbols: `RegionWithScore::createRegionsFromMD` is the source of regions; `runOnFunction` accumulates `Change` from `RPM.runOnRegion`.
- Dependencies/configuration: same `RPM` construction pattern as `RegionsFromBBs`.
- Integration role: metadata-driven region selection path, likely for targeted experimentation or test cases.
- Risks/study notes: actual metadata schema is not visible here; this file is only the dispatch layer.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/SeedCollection.cpp`
- Purpose: collects vectorization seed slices from load/store groups and runs a region-pass pipeline on each candidate slice.
- Important symbols: CLI knobs `sbvec-vec-reg-bits`, `sbvec-allow-non-pow2`, `sbvec-collect-seeds`; constructor validates optional aux arg `DiffTypesArgStr`; `runOnFunction` iterates store seed bundles, computes element width/address space/target vector register width, tries largest slices first, and invokes region passes on each non-empty slice.
- Dependencies/configuration: depends on `SeedCollector`, `VecUtils`, `TargetTransformInfo::getLoadStoreVecRegBitWidth`, `ScalarEvolution`, `DataLayout`, and the region pass builder.
- Integration role: entry point of the default pipeline; it defines candidate seed regions that downstream passes try to vectorize transactionally.
- Risks/study notes: visible code only iterates `SC.getStoreSeeds()`, so load-seed collection may be for other flows or omitted here; slice search can be expensive, hence the progressive halving and used-bit tracking.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionAcceptOrRevert.cpp`
- Purpose: commit-or-rollback region changes based on a scoreboard cost delta.
- Important symbols: CLI knob `sbvec-cost-threshold`; `runOnRegion` reads `RegionWithScore` before/after costs, computes `CostAfterMinusBefore`, and accepts tracker changes only when the delta is strictly less than `-CostThreshold`.
- Dependencies/configuration: uses `InstructionCost`, region scoreboard APIs, and the SandboxIR transaction tracker.
- Integration role: profitability gate at the end of a transactional region pipeline.
- Risks/study notes: the sign convention matters: lower `AfterCost` is better; equal or insufficient improvement reverts everything; cost reporting is debug-only.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/TransactionSave.cpp`
- Purpose: starts a transactional region by snapshotting IR state.
- Important symbols: `runOnRegion` just logs and calls `Rgn.getContext().save()`.
- Dependencies/configuration: depends on SandboxIR context tracker semantics.
- Integration role: pairs with accept/revert passes in the default pipeline so speculative vectorization can be undone.
- Risks/study notes: no change reporting; correctness depends entirely on external tracker behavior.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/RegionWithScore.cpp`
- Purpose: extends regions with cost accounting.
- Important symbols: `ScoreBoard::getCost` queries TTI instruction cost using the underlying LLVM instruction plus its operands; `ScoreBoard::remove` adjusts `AfterCost` for newly added region instructions and `BeforeCost` for original instructions removed from outside the region; `RegionWithScore::createRegionsFromMD` is a typed wrapper over `Region::createRegionsFromMD`.
- Dependencies/configuration: uses SandboxIR-to-LLVM bridging (`I->Val`) and `TargetTransformInfo`.
- Integration role: provides the cost data consumed by transaction-accept/revert decisions.
- Risks/study notes: cost semantics depend on whether an instruction is considered part of the region at removal time; only removal logic is visible here, not addition logic.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.cpp`
- Purpose: top-level LLVM function pass wrapper that builds SandboxIR, chooses a pass pipeline, filters functions, and runs the sandbox vectorizer.
- Important symbols: CLI knobs `sbvec-print-pass-pipeline`, `sbvec-passes`, and regex-based `sbvec-allow-files`; default pipeline is `seed-collection<tr-save,bottom-up-vec,load-store-vec,tr-accept-or-revert>`; `allowFile` parses comma-separated regexes; `runImpl` rejects unsupported targets/functions and clears `Ctx` after each run.
- Dependencies/configuration: depends on LLVM analyses `TTI`, `AA`, `SE`, SandboxIR `Context`, and `SandboxVectorizerPassBuilder`.
- Integration role: integration point with the new pass manager; preserves CFG analyses on change and owns pass-pipeline configuration.
- Risks/study notes: `Ctx` is pass-scoped and explicitly cleared to avoid stale LLVM/SandboxIR mappings; file filtering is for debugging; vectorization is skipped for targets with no vector registers or functions with `NoImplicitFloat`.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerIR.cpp`
- Purpose: specializes SandboxIR with a `PackInst` abstraction backed today by placeholder insertelement IR.
- Important symbols: `PackInst::create` builds a 2-lane vector from `PackOps[0]` using `InsertElement` into poison and returns either a new `PackInst` wrapper or a constant; `PackInst::classof` checks subclass ID; `SBVecContext::createPackInst` accepts insert/extract instruction sequences and registers a new pack value.
- Dependencies/configuration: uses SandboxIR `Instruction`, `Type`, and LLVM vector/constant builders.
- Integration role: intended as an IR-level representation for pack operations inside SandboxVectorizer.
- Risks/study notes: implementation is explicitly incomplete (`TODO: Replace with actual instruction sequence!`), hardcodes vector width 2, and only packs the first operand in visible code.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerPassBuilder.cpp`
- Purpose: maps textual pipeline elements to concrete SandboxVectorizer pass objects.
- Important symbols: `createRegionPass` expands `REGION_PASS` from `PassRegistry.def`; `createFunctionPass` expands `FUNCTION_PASS_WITH_PARAMS`; region passes currently assert that both `Args` and `AuxArg` are empty.
- Dependencies/configuration: includes every pass header plus the registry file.
- Integration role: factory layer used by both the top-level vectorizer and helper passes that run nested pipelines.
- Risks/study notes: region-pass parameter support is explicitly missing; the assertion string for `AuxArg` contains a typo/truncated message, which is cosmetic but visible in debug failures.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Scheduler.cpp`
- Purpose: schedules instruction bundles subject to dependency-graph constraints so scalar instructions can be clustered for vectorization.
- Important symbols: `SchedBundle::cluster`, `getTop`, `getBot`; `Scheduler::trySchedule`, `tryScheduleUntil`, `trimSchedule`, `scheduleAndUpdateReadyList`; `notifyCreateInstr` keeps scheduling state coherent when IR changes; `getBndlSchedState` distinguishes unscheduled, temporary singleton-scheduled, fully scheduled, and conflicting states.
- Dependencies/configuration: tightly coupled to `DependencyGraph`, `DGNode` schedule state, `ReadyList`, and instruction order within a single basic block.
- Integration role: legality and seed passes use it to prove that candidate instructions can be rearranged into a contiguous bundle without violating modeled deps.
- Risks/study notes: current implementation is same-BB only; control-dep handling relies on ready-list ordering outside the DAG; temporary singleton bundles are torn down and recomputed when later scheduling requests overlap.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SeedCollector.cpp`
- Purpose: collects grouped load/store “seed bundles” from a basic block for later vectorization attempts.
- Important symbols: compile-time caps `sbvec-seed-bundle-size-limit` and `sbvec-seed-groups-limit`; `SeedBundle::getSlice` finds a contiguous unused slice within a max bit budget and optionally enforces power-of-two total width; `SeedContainer::getKey` groups by base pointer, type-or-null, and opcode; `SeedCollector` registers an erase callback so deleted instructions are marked used.
- Dependencies/configuration: uses `ScalarEvolution`, `LoopAccessAnalysis`-related memory-base helpers, SandboxIR `Utils`, and LLVM type legality checks; `AllowDiffTypes` changes bundle keying by nulling the type component.
- Integration role: pre-pass discovery mechanism feeding `SeedCollection`.
- Risks/study notes: only simple loads/stores with vectorizable element types are accepted; scalable vectors and architecturally awkward FP types are excluded; used-seed handling is important because vectorization may erase original instructions while the collector still exists.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/VecUtils.cpp`
- Purpose: small utility implementations used across SandboxVectorizer.
- Important symbols: `VecUtils::getFloorPowerOf2` computes the highest power-of-two not exceeding `Num`; debug-only `dump` overloads print value/instruction bundles with indices.
- Dependencies/configuration: none beyond LLVM support/debug facilities.
- Integration role: shared helper for seed sizing and debug tracing.
- Risks/study notes: `getFloorPowerOf2(0)` returns `0`; most higher-level vector utilities are declared elsewhere, not here.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPRecipeBuilder.h`
- Purpose: declares the helper responsible for turning IR/VPlan instructions into concrete VPlan recipes during loop vectorization planning.
- Important symbols: constructor stores `VPlan`, legality, cost model, and `VPBuilder`; private helpers include `shouldWiden`, `tryToOptimizeInductionTruncate`, and `tryToWiden`; public entry points include `tryToCreateWidenNonPhiRecipe`, `tryToWidenMemory`, `widenIfHistogram`, `replaceWithFinalIfReductionStore`, and `handleReplication`.
- Dependencies/configuration: depends on loop-vectorizer planning types (`LoopVectorizationPlanner`, `VPlan`, legality/cost-model classes, `VFRange`, `HistogramInfo`).
- Integration role: front-end recipe selection layer for LLVM’s loop vectorizer, separate from SandboxVectorizer.
- Risks/study notes: header exposes the decision surface but not implementations; widening and replication decisions are range-sensitive via `VFRange`.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlan.cpp`
- Purpose: implements the core VPlan IR, cloning, printing, costing, execution into LLVM IR, block/region utilities, value tracking, and several loop-vectorizer support routines.
- Important symbols: broad coverage includes `VPValue`/`VPRecipeValue` ownership and RAUW, `VPBasicBlock`/`VPRegionBlock` execution and cloning, `VPlan::execute` and `cost`, `VPTransformState` scalar/vector materialization, `VPlanPrinter`, `VPSlotTracker`, `VPBuilder` helpers, and loop-metadata/profile updates in `LoopVectorizationPlanner`.
- Dependencies/configuration: heavily integrated with LLVM IR (`IRBuilder`, CFG, LoopInfo, DTU, metadata), loop-vectorization legality/costing/planning, and debug/printing options like `vplan-print-in-dot-format`.
- Integration role: this is the main plan representation/execution engine for LLVM’s loop vectorizer; it builds, manipulates, costs, clones, prints, and lowers vectorization plans.
- Risks/study notes: many correctness-sensitive invariants are assert-backed, especially around parent/entry/exit structure, recipe defs/users, and cloned operand remapping; execution mutates CFG/LoopInfo/DTU in detail; scalable-vector limitations are still explicit in places such as replicate-region costing and scalarization overhead.
