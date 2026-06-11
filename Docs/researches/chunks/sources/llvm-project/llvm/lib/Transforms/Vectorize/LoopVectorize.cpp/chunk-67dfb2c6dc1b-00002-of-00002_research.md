## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`

**Purpose:** This chunk covers the late planning, VPlan recipe construction, cost gating, epilogue-vectorization setup, CFG connection, and pass-manager integration for LLVM’s loop vectorizer.

**Important symbols/configuration:**
- `VPRecipeBuilder`: converts scalar `VPInstruction`s into widening, replication, memory, induction, histogram, cast, GEP, and reduction-related recipes.
- `LoopVectorizationPlanner::buildVPlans` / `tryToBuildVPlan`: build and specialize VPlans across VF ranges, apply VPlan transforms, clamp VF ranges, and attach recipes.
- `addReductionResultComputation`: materializes final reduction values in the middle block, handles `AnyOf`, `FindIV`, truncation/extension, predicated selects, and reduction start vectors.
- `getEpilogueLowering` / `getEpilogueTailLowering`: decide scalar epilogue vs tail folding based on opt-size, loop hints, command-line policies, TTI hooks, and epilogue-vectorization support.
- `LoopVectorizePass::processLoop`: main per-loop legality, profitability, diagnostics, VPlan selection, runtime-check generation, and execution path.
- `LoopVectorizePass::run`: new pass manager entry point; obtains analyses and preserves `LoopAnalysis`, `DominatorTreeAnalysis`, `ScalarEvolutionAnalysis`, and `LoopAccessAnalysis` after changes.
- Visible knobs include `TailFoldingPolicy`, `EpilogueTailFoldingPolicy`, `EnableEpilogueVectorization`, `EnableEarlyExitVectorization`, `EnableInterleavedMemAccesses`, `ForceOrderedReductions`, `TinyTripCountVectorThreshold`, and `VectorizeMemoryCheckThreshold`.

**Dependencies:** The code is tightly coupled to LLVM loop analyses and VPlan infrastructure: `Loop`, `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `PredicatedScalarEvolution`, `LoopAccessInfo`, `LoopVersioning`, `TargetTransformInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `AssumptionCache`, `DemandedBits`, `BlockFrequencyInfo`, `InterleavedAccessInfo`, and many `VP*Recipe`/`VPlanTransforms` classes.

**Integration role:** This is the bridge between legality/cost decisions and emitted vector IR. It builds VPlans, transforms them into target-specific recipes, adds runtime/minimum-trip checks, executes selected plans through `InnerLoopVectorizer` or epilogue vectorizers, updates CFG/DominatorTree state, and emits optimization remarks.

**Risks and sharp edges:**
- VF range clamping is central; wrong clamping can attach recipes to invalid VF ranges.
- Epilogue vectorization is delicate: it reuses expanded SCEVs, rewrites resume values, moves PHIs/instructions, redirects runtime-check edges, and repairs scalar resume PHIs.
- Reduction handling is high risk, especially `AnyOf`, `FindIV`, `FindLast`, predicated reductions, truncated reductions, and poison/undef freezing.
- Tail folding policy conflicts are handled defensively, but epilogue tail folding is explicitly reported as unsupported in this path.
- Runtime checks are profitability-gated; invalid or always-failing checks cause bailout.
- Outer-loop vectorization follows a restricted path and asserts runtime checks are not supported there in the native path.
- Many invariants are enforced by assertions, so release builds depend on earlier legality/planning being correct.

**Study notes:**
- Start with `processLoop`; it shows the complete vectorization decision pipeline.
- Then read `buildVPlans` and `tryToBuildVPlan` to understand how scalar VPlan0 becomes candidate vector plans.
- `VPRecipeBuilder` explains how individual scalar operations become vector recipes.
- Epilogue vectorization is split across `preparePlanForMainVectorLoop`, `preparePlanForEpilogueVectorLoop`, and `connectEpilogueVectorLoop`.
- Cost/profitability logic for runtime checks is concentrated in `isOutsideLoopWorkProfitable`.
