## `sources/llvm-project/llvm/lib/Transforms/Scalar/Float2Int.cpp`
Implements `Float2IntPass`, a function pass that rewrites losslessly-integer-valued FP subgraphs into integer IR. It seeds from FP-to-int roots (`FPToUI`, `FPToSI`, supported `FCmp`), walks backward over defs to collect a transformable region, computes `ConstantRange` facts forward, then validates each equivalence-class partition before rewriting and deleting the old FP instructions.

Important symbols/configuration:
- `MaxIntegerBW` (`float2int-max-integer-bw`, default `64`) caps considered integer width.
- `mapFCmpPred`, `mapBinOpcode` map FP ops/preds onto integer equivalents.
- State: `Roots`, `SeenInsts`, `ConvertedInsts`, `ECs`, `Ctx`.
- Range sentinels: `badRange()` uses full set as poison/failure; `unknownRange()` uses empty set as “not computed yet”.
- Main phases: `findRoots()`, `walkBackwards()`, `walkForwards()`, `validateAndTransform()`, `convert()`, `cleanup()`.

Dependencies/integration:
- Uses `DominatorTree` to skip unreachable blocks and avoid malformed IR in dead code.
- Uses `ConstantRange`, `APFloat`, `APSInt`, `DataLayout`, `IRBuilder`.
- New PM entrypoint preserves CFG analyses on change.

Risks/limitations:
- Explicit `FIXME` for `select` and `phi`; unsupported nodes poison a region.
- Handles only scalar FP values; vectors are skipped.
- Signedness is coarse: `FCmp` maps to signed integer predicates, and conversion logic assumes representable signed ranges.
- Constant handling rejects non-finite values and negative zero unless `nsz` semantics allow it.
- Safety depends on every non-root user being inside the seen subgraph; otherwise transformation is abandoned.

Study notes:
- The two-phase walk avoids recursive DFS blowup and lets range computation happen def-before-use.
- `UIToFP`/`SIToFP` are treated as clean termination points: they seed an integer range but are themselves rewritten to integer extends/truncs inside the converted region.
- Actual bitwidth choice is derived from the unioned range and target legal integer types, then checked against FP mantissa precision to preserve exactness.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVN.cpp`
Core scalar `GVNPass` implementing global value numbering, load elimination, scalar PRE, load PRE, equality propagation, dead-edge reasoning, and some CFG cleanup. It uses a custom `ValueTable` rather than a separate VN analysis, with optional `MemoryDependenceAnalysis` or `MemorySSA` support for memory-sensitive numbering.

Important symbols/configuration:
- Command-line knobs: `enable-scalar-pre`, `enable-load-pre`, `enable-load-in-loop-pre`, `enable-split-backedge-in-load-pre`, `enable-gvn-memdep`, `enable-gvn-memoryssa`, plus limits like `gvn-max-num-deps`, `gvn-max-block-speculations`, `gvn-max-num-visited-insts`, `gvn-max-num-insns`.
- `GVNPass::Expression` is the structural VN key; it encodes opcode, type, value-numbered operands, and selected attributes.
- `AvailableValue` / `AvailableValueInBlock` model materializable replacements for load elimination (`SimpleVal`, `LoadVal`, `MemIntrin`, `UndefVal`, `SelectVal`).
- `LeaderMap` stores dominating representatives per value number.
- Major routines: `lookupOrAdd*`, `processInstruction`, `processLoad`, `processNonLocalLoad`, `PerformLoadPRE`, `performLoopLoadPRE`, `performScalarPRE`, `propagateEquality`, `iterateOnFunction`.

Dependencies/integration:
- Tight coupling with `AA`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`.
- Memory handling is dual-mode: MemDep-based nonlocal load reasoning or MemorySSA-based expression hashing for loads/stores/readonly calls.
- Maintains `MemorySSAUpdater` and `DomTreeUpdater` when mutating IR/CFG.
- Supports both new PM (`run`) and legacy PM (`GVNLegacyPass`).

Risks/limitations:
- Comments note analysis-order sensitivity in `run`; changing `getResult` ordering can hurt effectiveness.
- Many heuristics are bounded for compile time, so PRE/load elimination can intentionally miss profitable cases.
- PRE refuses many cases: unsafe speculation, indirect branches, EH pads, backedge critical edges, unavailable phi-translation.
- Memory optimizations are conservative around atomics, volatile/ordered access, convergent calls, coroutines, ASan/HWASan, and implicit control flow.
- State invalidation is delicate: VN caches, leader tables, MemDep pointer caches, phi-translation cache, and dead-block handling all need synchronization.

Study notes:
- The file mixes classic CSE-style VN with PRE and path-sensitive equality propagation; it is not just redundancy elimination.
- `IsValueFullyAvailableInBlock` uses a tri-state speculative availability lattice to control recursive predecessor exploration.
- Load elimination logic is especially rich: it can forward from stores, loads, memintrinsics, allocas/lifetime starts, selects, and can synthesize SSA with inserted loads plus PHIs.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVNHoist.cpp`
Implements `GVNHoistPass`, which hoists equivalent scalar expressions, loads, stores, and some calls from divergent branches to a common dominator, primarily for code-size reduction and sometimes latency/ILP wins. It relies on GVN-style numbering plus an ANTIC/CHI formulation over the inverse CFG rather than simple pairwise matching.

Important symbols/configuration:
- Knobs: `gvn-max-hoisted`, `gvn-hoist-max-bbs`, `gvn-hoist-max-depth`, `gvn-hoist-max-chain-length`.
- Candidate collectors: `InsnInfo`, `LoadInfo`, `StoreInfo`, `CallInfo`.
- `VNType` distinguishes equivalence classes; for loads it combines pointer VN with result type, for stores pointer VN with stored-value VN.
- `CHIArg`, `OutValuesType`, `InValuesType` model outgoing anticipable values on reverse-control edges.
- Main routines: `computeInsertionPoints`, `insertCHI`, `findHoistableCandidates`, `safeToHoistLdSt`, `makeGepOperandsAvailable`, `hoist`, `hoistExpressions`, `run`.

Dependencies/integration:
- Requires `DominatorTree`, `PostDominatorTree`, `AliasAnalysis`, `MemoryDependenceResults`, `MemorySSA`.
- Uses `MemorySSAUpdater` to move/remove accesses when hoisting loads/stores.
- Reuses `GVNPass::ValueTable` for expression numbering.
- New PM preserves dominator tree and MemorySSA on change.

Risks/limitations:
- Explicit policy disables scalar hoisting across side-effecting calls and disables standalone GEP hoisting (`HoistingGeps = false`) unless pulled along to support hoisted loads/stores.
- Safety checks reject paths with EH, address-taken/EH-pad blocks, memory-use interference, excessive path length, or unavailable operands.
- Hoisting depth and chain-length caps are compile-time guards that can leave opportunities behind.
- Memory hoisting depends on exact `MemorySSA` dominance reasoning and careful metadata/alignment merging; mistakes here would be semantic.

Study notes:
- The interesting idea is factoring reachability with CHI nodes at inverse dominance frontiers, so hoistability is tested once per value class instead of by repeated path queries.
- Loads/stores/calls are partitioned separately because legality differs sharply by memory behavior.
- When operands are unavailable, the pass can synthesize dominating GEP computations instead of abandoning the hoist.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GVNSink.cpp`
Implements `GVNSinkPass`, which sinks equivalent instruction suffixes from predecessor blocks into a common successor to reduce static instruction count and expose if-conversion. Unlike standard GVN, it uses a post-value-numbering notion where equivalence is driven by identical use structure rather than identical operand structure.

Important symbols/configuration:
- `SinkingInstructionCandidate` scores a possible sink by blocks covered, instructions sunk, PHIs needed, memory instructions, and split-edge penalty.
- `ModelledPHI` is a structural representation of existing or hypothetical PHIs, used to decide whether a sunk suffix is representable.
- Local `ValueTable` assigns numbers from `InstructionUseExpr`, which hashes sorted uses and memory-following state via `getMemoryUseOrder()`.
- Driver flow: `sinkBB()`, `analyzeInstructionForSinking()`, `sinkLastInstruction()`, `foldPointlessPHINodes()`.

Dependencies/integration:
- Uses `LockstepReverseIterator` to walk predecessor instruction streams in parallel from the end.
- Can split predecessor sets via `SplitBlockPredecessors` if only a subset of predecessors participates.
- Reuses `GVNExpression` helpers and generic local/CSE metadata merging utilities.
- New PM returns `PreservedAnalyses::none()` on change.

Risks/limitations:
- Only handles join blocks with at least two suitable predecessors and mostly simple terminators; otherwise it bails out.
- Refuses instructions whose semantics are fragile under movement (`PHI`, EH pad, `alloca`, token types).
- Memory equivalence is approximate and specialized to the sinking pattern; `getMemoryUseOrder()` assumes a narrow structural setting.
- Sinking requires inserted PHIs to be type-consistent and representable; indirect-call creation is explicitly blocked.

Study notes:
- This pass is effectively the mirror image of hoisting/PRE: it finds common suffixes just above a merge.
- Candidate quality is not “sink as much as possible” blindly; it trades instruction duplication removed against PHI creation and edge-splitting.
- The post-use numbering is the key abstraction difference from `GVN.cpp`.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GuardWidening.cpp`
Implements guard widening for `llvm.experimental.guard` and optionally widenable-condition branches. The pass merges dominated runtime checks into dominating guards/branches by strengthening earlier conditions, exploiting the legal property that guards may fail more often if deoptimization preserves correctness.

Important symbols/configuration:
- `WidenBranchGuards` controls whether widenable-condition branches participate.
- Helpers: `getCondition`, `setCondition`, `eliminateGuard`, `findInsertionPointForWideCondition`.
- `GuardWideningImpl` owns the algorithm, parameterized by `DominatorTree`, optional `PostDominatorTree`, `LoopInfo`, `AssumptionCache`, optional `MemorySSAUpdater`, a domtree root, and a `BlockFilter`.
- Profitability enum `WideningScore` ranks candidates.
- Core routines: `eliminateInstrViaWidening`, `computeWideningScore`, `canBeHoistedTo`, `makeAvailableAt`, `mergeChecks`, `hoistChecks`, `freezeAndPush`, `parseRangeChecks`, `combineRangeChecks`.

Dependencies/integration:
- Uses guard/widenable-condition utilities from analysis and transform support headers.
- Works both as a function pass and a loop pass; the loop pass limits scope to loop blocks plus preheader.
- Optionally updates MemorySSA when removing guards.
- Preserves CFG analyses and MemorySSA when successful.

Risks/limitations:
- File comment explicitly says the pass is not production-tuned and has quadratic behavior in guard count.
- Profitability is heuristic and conservative around loops, sibling loops, hotter blocks, and hoisting legality.
- Hoisting requires speculative safety and no memory reads in hoisted instructions.
- Poison handling is nontrivial: `freezeAndPush` may insert `freeze` and drop poison-generating flags to keep widened conditions legal.
- Range-check combining is specialized to certain unsigned compare forms and non-negative length assumptions.

Study notes:
- The pass distinguishes “widening condition synthesis is as cheap as one check” from “legal but maybe not cheaper”; that drives score selection.
- Widenable branches need special insertion-point handling to avoid turning loop-invariant widenable conditions into loop-variant conditions.
- Range-check fusion is a notable sub-optimization: multiple `base + offset u< length` checks can collapse to endpoint checks under precise arithmetic conditions.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/IVUsersPrinter.cpp`
A minimal loop printer pass: `IVUsersPrinterPass::run` requests `IVUsersAnalysis` for the loop and prints it to `OS`, preserving all analyses.

Important symbols/configuration:
- `IVUsersPrinterPass::run`.
- `DEBUG_TYPE` is set but unused beyond standard pass conventions.

Dependencies/integration:
- Depends directly on `llvm/Analysis/IVUsers.h`.
- Operates under the loop pass manager using `LoopAnalysisManager` and `LoopStandardAnalysisResults`.

Risks/limitations:
- Pure reporting pass; no transformation or validation logic.
- Output quality and semantics depend entirely on `IVUsersAnalysis::print`.

Study notes:
- This file is mainly plumbing for exposing IV-user analysis results in the pass pipeline; it contains no independent analysis logic.
