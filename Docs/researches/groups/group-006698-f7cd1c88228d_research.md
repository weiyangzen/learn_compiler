## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopIdiomVectorize.cpp`
Purpose: implements a specialized loop pass that recognizes two narrow idioms the general loop vectorizer does not reliably handle yet: byte-wise first-mismatch scans and `find_first_of`-style first-match scans over byte arrays. It rewrites scalar loop CFG into new vector/scalar fallback CFGs with explicit runtime safety checks.

Important symbols/configuration:
- `DisableAll`, `DisableByteCmp`, `DisableFindFirstByte`, `ByteCmpVF`, `LITVecStyle`, `VerifyLoops` are hidden CLI knobs controlling enablement, VF, masked vs predicated lowering, and loop verification.
- `LoopIdiomVectorizePass::run` wires loop analyses and remark emission, then delegates to `LoopIdiomVectorize::run`.
- `LoopIdiomVectorize::recognizeByteCompare` and `recognizeFindFirstByte` are strict structural matchers; they reject almost any CFG/instruction shape deviation.
- `expandFindMismatch` / `createMaskedFindMismatch` / `createPredicatedFindMismatch` build the replacement vector loop for mismatch search.
- `expandFindFirstByte` builds a new outer+inner vector loop around `llvm.experimental.vector.match`.
- `fixSuccessorPhis` repairs exit PHIs after CFG surgery.

Dependencies:
- Uses `LoopVectorizeHints` from legality to honor loop metadata and vectorization-disable hints.
- Heavy IR surgery via `IRBuilder`, `SplitBlock`, `DomTreeUpdater`, `LoopInfo`, `DominatorTree`.
- Target gating via `TargetTransformInfo`: scalable vector support, minimum page size, intrinsic cost.
- Uses vector intrinsics such as `get_active_lane_mask`, `vp_load`, `vp_cttz_elts`, `experimental_vector_match`, `experimental_cttz_elts`.

Integration role:
- Runs before or alongside general loop vectorization as an opportunistic canonicalization-by-replacement pass.
- Preserves correctness by inserting runtime checks for page-boundary crossing and by building scalar fallback loops.
- Emits remarks through `OptimizationRemarkEmitter`, but mostly relies on debug logging and legality-style gating rather than broad diagnostics.

Risks:
- Pattern matching is intentionally brittle: fixed block counts, fixed instruction count ceilings, specific PHI/add/GEP/load/branch structure, mostly 32-bit IVs.
- Correctness depends on manual CFG/LCSSA maintenance; code explicitly updates DT/LI and optionally verifies loops, which signals transformation fragility.
- Page-boundary safety model depends on `TTI::getMinPageSize`; unsupported or odd targets simply disable the transform.
- Some comments/TODOs show missing cases: 64-bit IVs, inverse predicates, post-compare increments, more general PHI exits, configurable VF for `find_first_of`.

Study notes:
- Read this as “targeted CFG synthesis”, not normal vectorization: it builds whole replacement loops by hand.
- Compare masked vs predicated lowering paths; they implement the same search semantics with different intrinsic families.
- The pass shows how LLVM handles early-exit vectorization today when legality/costing in the general vectorizer is insufficient.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp`
Purpose: central legality analysis for loop vectorization. It classifies inductions/reductions/recurrences, validates CFG shape, checks memory safety/dependences, handles if-conversion requirements, and decides whether special cases such as outer-loop vectorization, histograms, or early-exit loops are legal.

Important symbols/configuration:
- CLI knobs: `EnableIfConversion`, `AllowStridedPointerIVs`, `HintsAllowReordering`, `VectorizeSCEVCheckThreshold`, `PragmaVectorizeSCEVCheckThreshold`, `ForceScalableVectorization`, `EnableHistogramVectorization`.
- `LoopVectorizeHints` parses loop metadata, applies command-line overrides, and reports disablement through ORE.
- `canVectorize()` is the top-level gate sequence: CFG, if-conversion, instruction legality, countability/early-exit handling, memory legality, SCEV runtime-check complexity.
- `canVectorizeInstr` is the main per-instruction classifier for PHIs, reductions, inductions, calls/intrinsics, types, nontemporal ops, and outside-loop users.
- `canVectorizeMemory` delegates to `LoopAccessInfo` and adds special handling for invariant-address stores and indirect-unsafe histogram patterns.
- `isVectorizableEarlyExitLoop` and `canUncountableExitConditionLoadBeMoved` are the notable new legality paths for uncountable early exits.

Dependencies:
- Core analyses: `LoopInfo`, `DominatorTree`, `PredicatedScalarEvolution`, `LoopAccessInfo`, `AliasAnalysis`, `TargetLibraryInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`.
- Pattern matching via `PatternMatch`, recurrence/induction logic via `RecurrenceDescriptor` and `InductionDescriptor`.
- Uses TLI/VFDatabase to reason about vector library calls or scalarization fallbacks.

Integration role:
- Sits in front of the planner/cost model and establishes the legal search space the planner may consider.
- Exposes discovered structure to later stages: primary/widest inductions, reductions, fixed-order recurrences, masked ops, histogram matches, early-exit traits, runtime predicates.
- Also feeds user-facing diagnostics through `reportVectorizationFailure` and hint-specific remarks.

Risks:
- This file mixes pure legality with profitability-like hard thresholds (`VectorizeSCEVCheckThreshold`), which can hide feasible transformations behind compile-time heuristics.
- Many paths are conservative and shape-sensitive: outer loops require uniform nests; non-header PHIs are treated specially; predication support depends on exact instruction side-effect properties.
- Early-exit support is narrow and easy to break: no reductions/recurrences, strict latch/countability requirements, restricted load-movement conditions, read-write early exits still rejected later.
- Runtime-check predicates are crucial; outside-loop uses are only tolerated when PSE predicates are always true.

Study notes:
- `LoopVectorizeHints` is worth studying separately; it is the policy bridge between metadata, command-line flags, and legality.
- The legality object is not just “yes/no”; it accumulates structural facts later consumed by planning and cost modeling.
- The histogram path is a good example of legality recognizing a high-level idiom inside otherwise unsafe indirect memory dependences.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp`
Purpose: implements vectorization-factor selection logic that is independent of detailed per-plan cost modeling, plus planner-side profitability comparison utilities. It translates legality and target properties into feasible fixed/scalable VF ranges and outer-loop VF choices.

Important symbols/configuration:
- CLI knobs: `MaximizeBandwidth`, `UseWiderVFIfCallVariantsPresent`, `ConsiderRegPressure`, `ForceTargetSupportsScalableVectors`, `PreferInLoopReductions`, `ForceTargetSupportsMaskedMemoryOps`, `ForceTargetSupportsGatherScatterOps`.
- `VFSelectionContext` is the main state holder for target/legality-driven VF selection.
- `computeFeasibleMaxVF` computes max safe fixed/scalable VFs from dependence limits, target register width, user hints, trip count, masking/epilogue constraints.
- `isScalableVectorizationAllowed` and `getMaxLegalScalableVF` centralize scalable-vector gating.
- `collectElementTypesForWidening`, `getSmallestAndWidestTypes`, `collectInLoopReductions`, `computeMinimalBitwidths` prepare inputs for later costing/planning.
- `LoopVectorizationPlanner::isMoreProfitable` compares candidate VFs using per-lane cost, estimated vscale, code-size mode, and small-trip-count tail behavior.
- `computeVPlanOuterloopVF` picks an outer-loop VF directly from target register width or the user VF.

Dependencies:
- Tight coupling to `LoopVectorizationLegality`, `TargetTransformInfo`, `PredicatedScalarEvolution`, `OptimizationRemarkEmitter`, and reduction descriptors.
- Uses TTI register-width hooks, `vscale_range` attributes, and legality’s safe-width/dependence information.
- Planner-side comparisons assume later VPlan cost results and scalar fallback costs are available.

Integration role:
- Bridges legality and detailed VPlan costing: determines which VFs are worth building/costing at all.
- Encodes target policy decisions such as bandwidth maximization, masked/gather/scatter legality, scalable enablement, and register-pressure screening.
- Supplies outer-loop vectorization with a simpler VF derivation path than inner-loop candidate enumeration.

Risks:
- Several decisions are heuristic and target-policy-heavy; small changes in TTI hooks or flags can materially alter search space.
- Scalable VF handling relies on conservative global checks against a maximal scalable VF; unsupported one-off operations can disable all scalable candidates.
- Trip-count clamping and scalar-epilogue adjustments are subtle; wrong assumptions can create dead vector loops or distort profitability.
- The profitability comparison uses estimated `vscale` and simplified total-cost formulas, so results depend on tuning assumptions rather than exact runtime behavior.

Study notes:
- This file is mainly “candidate space construction”, not actual VPlan building.
- Follow `computeFeasibleMaxVF` first; it is the best summary of how legality, target width, and user hints interact.
- The distinction between fixed/scalable VF pairs is central to newer LLVM vectorizer behavior.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.h`
Purpose: declares the planner-side interfaces and data structures for VPlan-based loop vectorization, including the `VPBuilder` helper, vectorization-factor records, fixed/scalable VF pairing, VF-selection context, and the `LoopVectorizationPlanner` orchestration API.

Important symbols/configuration:
- `getMaxVScale` and `reportVectorizationInfo` are planner-level utilities shared with the `.cpp`.
- `VPBuilder` is a VPlan IR-construction helper analogous to `IRBuilder`, with insertion-point management and helpers for VP instructions, PHIs, casts, pointer arithmetic, SCEV expansion, memory intrinsics, and RAII insert-point guarding.
- `VectorizationFactor` carries chosen `Width`, vector loop `Cost`, scalar `Cost`, and minimum profitable trip count.
- `FixedScalableVFPair` packages separate fixed and scalable candidate maxima.
- `VFSelectionContext` stores target/legality/planner state and exposes APIs for feasible max VF calculation, masking/gather legality, reduction classification, runtime-check gating, outer-loop VF selection, and minimal bitwidth computation.
- `LoopVectorizationPlanner` is the main orchestrator API: `plan`, `computeBestVF`, `selectInterleaveCount`, `executePlan`, epilogue planning, runtime check attachment, and metadata/profile updates.

Dependencies:
- Includes `VPlan.h`, TTI, instruction-cost support, and forward-declares most legality/planner collaborators.
- Anonymous-namespace forward declaration of `GeneratedRTChecks` indicates planner internals share a private helper type with implementation.
- Header is tightly coupled to LLVM’s VP recipe class hierarchy (`VPInstruction`, `VPPhi`, `VPWidenPHIRecipe`, `VPVectorPointerRecipe`, etc.).

Integration role:
- Defines the public planner surface between legality/cost model/VPlan construction/execution.
- `VPBuilder` provides the low-level abstraction used while constructing VPlans without directly manipulating recipe lists.
- `LoopVectorizationPlanner` encapsulates the end-to-end workflow after legality succeeds.

Risks:
- The header exposes a broad interface surface with strong coupling to both legacy legality state and VPlan internals; refactors in either layer will ripple here.
- `VPBuilder` has many convenience constructors/helpers; correctness depends on insertion-point discipline and callers understanding when values are inserted vs returned detached.
- Comments acknowledge transitional architecture: some cost work still depends on legality state, epilogue handling has temporary workarounds, and VPlan cost infrastructure is not fully standalone.

Study notes:
- Read this header as the contract for planner internals: the `.cpp` files fill in policy, but this file shows the main abstractions.
- `VPBuilder` is especially useful for understanding how LLVM models vectorized IR before lowering back to normal LLVM IR.
- The split between `VFSelectionContext` and `LoopVectorizationPlanner` is deliberate: one narrows legal/target candidate VFs, the other builds/plans/executes VPlans.
