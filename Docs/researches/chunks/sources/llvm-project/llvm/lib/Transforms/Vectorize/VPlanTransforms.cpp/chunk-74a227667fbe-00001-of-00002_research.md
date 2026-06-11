## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp`

Partial-view note: this chunk covers the bulk of LLVM VPlan-to-VPlan canonicalization/lowering utilities, but it ends mid-function inside partial-reduction matching.

Purpose: this file is the transform hub for LLVM’s loop-vectorizer VPlan IR. It rewrites abstract or mixed VPlan forms into more legal, cheaper, or more target-friendly forms before final emission, and also performs late lowering of abstract recipes into executable/concrete recipes.

Important symbols and visible transform clusters:
- `VPlanTransforms::tryToConvertVPInstructionsToVPRecipes`: converts generic `VPInstruction`/`VPPhi` nodes backed by IR into specific widening/replication recipes (`VPWidenLoadRecipe`, `VPWidenStoreRecipe`, `VPWidenIntrinsicRecipe`, `VPReplicateRecipe`, etc.). It explicitly rejects non-widenable calls and `experimental_noalias_scope_decl`.
- Replicate-region shaping: `createReplicateRegion`, `addReplicateRegions`, `mergeReplicateRegionsIntoSuccessors`, `sinkScalarOperands`, `mergeBlocksIntoPredecessors`, `createAndOptimizeReplicateRegions`. These turn predicated replicate recipes into triangular regions and then simplify CFG/placement.
- Dead/simplify/CSE pipeline: `removeDeadRecipes`, `simplifyRecipe`, `simplifyRecipes`, `simplifyBlends`, `cse`, `removeBranchOnConst`, `removeRedundantExpandSCEVRecipes`. This is the main algebraic cleanup layer.
- Induction handling: `removeRedundantInductionCasts`, `createScalarIVSteps`, `replaceWideCanonicalIVWithWideIV`, `legalizeAndOptimizeInductions`, `optimizeInductionLiveOutUsers`, `optimizeFindIVReductions`, `expandVPWidenIntOrFpInduction`, `expandVPWidenPointerInduction`, `expandVPDerivedIV`. This is a major concern of the file.
- EVL/ALM support: `addActiveLaneMask`, `addExplicitVectorLength`, `optimizeEVLMasks`, `simplifyKnownEVL`, `convertEVLExitCond`, `tryToReplaceALMWithWideALM`, `fixupVFUsersForEVL`. These visible routines show explicit support for tail-folding and vector-predication style plans.
- Materialization/lowering: `convertToConcreteRecipes`, `materializeBroadcasts`, `materializeFactors`, `materializeVectorTripCount`, `materializeBackedgeTakenCount`, `materializePacksAndUnpacks`, `expandSCEVs`.
- Memory-layout/vector-memory transforms: `createInterleaveGroups`, `hoistPredicatedLoads`, `sinkPredicatedStores`, `narrowInterleaveGroups`, `dropPoisonGeneratingRecipes`, `truncateToMinimalBitwidths`.
- Early-exit CFG handling: `handleUncountableEarlyExits`, `expandBranchOnTwoConds`, `dissolveLoopRegions`.

Dependencies/configuration visible in the chunk:
- Core VPlan infrastructure: `VPlan`, `VPBuilder`, `VPlanCFG`, `VPlanDominatorTree`, `VPlanAnalysis`, `VPlanUtils`, `VPlanVerifier`, pattern matchers.
- ScalarEvolution-heavy reasoning: `PredicatedScalarEvolution`, `SCEVPatternMatch`, `SCEVExpander`. Many legality/profitability checks are SCEV-driven.
- Target hooks: `TargetTransformInfo` cost queries drive induction width changes, partial-reduction formation, interleave narrowing, and other profitability decisions.
- Alias reasoning: `MemoryLocation`, `ScopedNoAliasAAResult`, plus local `SinkStoreInfo` for conservative hoist/sink of predicated memory ops.
- Metadata/IR flags: `VPIRFlags`, `VPIRMetadata`, `MDBuilder`; transforms frequently intersect metadata or drop poison-generating flags.
- Global/extern config implied by use: `EnableWideActiveLaneMask` affects ALM widening.

Integration role:
- This sits between VPlan construction/analysis and final code generation. It normalizes plans for costing, narrows or specializes plans to chosen `VF/UF`, legalizes recipes for scalar/vector use patterns, and later expands abstract recipes into CFG-ready concrete recipes.
- `optimize()` is the visible pass-order spine for pre-lowering cleanup.
- `optimizeForVFAndUF()` specializes a plan after a concrete `(VF, UF)` choice.
- `convertToConcreteRecipes()` is the visible handoff point from abstract VPlan operations to executable recipe forms.

Risks and tricky areas:
- Many transforms assume strict dominance/CFG shapes, especially replicate regions, single-successor chains, single-block loops, and latch/middle/header conventions. These are correctness-sensitive.
- Several routines deliberately bail out on scalable VFs, mixed scalar/vector users, predicated recipes, or unsupported exit forms; coverage is intentionally partial rather than universal.
- Poison/nowrap/fast-math handling is subtle. The file often drops flags conservatively (`dropPoisonGeneratingFlags`, reduction wrap clearing, induction flag intersection) to avoid miscompiles.
- Type consistency is a recurring hazard. `VPTypeAnalysis` is used constantly, and some transforms explicitly avoid invalidating cached type info or re-check it in `#ifndef NDEBUG`.
- Memory-motion transforms rely on metadata or SCEV-distance proofs; when proof is unavailable they conservatively refuse to hoist/sink.
- `narrowInterleaveGroups` mutates plan structure and may clone/split plans by VF; that is powerful but tightly constrained.
- This chunk ends in the middle of partial-reduction matching (`matchExtendedReductionOperand`), so the full reduction-rewrite story is incomplete here.

Study notes:
- Start with `optimize()` to understand the intended pass ordering.
- Then read the induction path: `legalizeAndOptimizeInductions`, `optimizeInductionLiveOutUsers`, `replaceWideCanonicalIVWithWideIV`, and the later expansion helpers.
- For predication/tail-folding, follow `addActiveLaneMask`, `addExplicitVectorLength`, `optimizeEVLMasks`, and `convertEVLExitCond`.
- For memory transforms, compare `createInterleaveGroups`, `hoistPredicatedLoads`, `sinkPredicatedStores`, and `dropPoisonGeneratingRecipes`.
- For final lowering, `convertToConcreteRecipes` is the best anchor because it shows which abstract VPlan ops are expected to survive until emission.
