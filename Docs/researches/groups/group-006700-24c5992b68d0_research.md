## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlan.h`
Purpose: core VPlan IR for LLVM loop vectorization. It defines the hierarchical CFG (`VPBlockBase`, `VPBasicBlock`, `VPRegionBlock`), the recipe/value system (`VPRecipeBase`, `VPSingleDefRecipe`, `VPValue`-based defs/users), and the top-level `VPlan` container that holds vectorization candidates, live-ins, VF/UF sets, loop-region state, and execution/cost hooks.

Important symbols/configuration:
- `VPBlockBase` models CFG topology, parent region nesting, and plan ownership; hierarchical predecessor/successor helpers are central for region-aware traversals.
- `VPRecipeBase` is the polymorphic execution/cost/cloning unit; `VPRecipeTy` and `VP_CLASSOF_IMPL` encode custom RTTI over many recipe subclasses.
- `VPIRFlags` is a packed flag carrier for compare predicates, wrap flags, FMF, GEP nowrap, reduction flags, etc.; `static_assert(sizeof(VPIRFlags) <= 3)` makes layout size an ABI-sensitive constraint.
- `VPIRMetadata` preserves only propagatable IR metadata and supports intersection/clone/apply.
- `VPInstruction` extends LLVM opcodes with VPlan-only opcodes such as `ActiveLaneMask`, `BranchOnTwoConds`, `AnyOf`, `FirstActiveLane`, `MaskedCond`, `WideIVStep`, `VScale`.
- Recipe families cover widening, replication, interleaving, reductions, induction/header PHIs, memory ops, SCEV expansion, branch-on-mask, and expression grouping.
- `VPlan` tracks vector loop structure, scalar-header/exit wrappers, trip count symbols, live-in `VPIRValue`s, applicable VFs/UFs, and block allocation ownership.

Dependencies:
- Heavy dependence on LLVM IR and analysis types: `Instruction`, `PHINode`, `FastMathFlags`, `InductionDescriptor`, `InterleaveGroup`, `MemoryLocation`, `RecurrenceDescriptor`, `InstructionCost`, `ElementCount`.
- Depends on `VPlanValue.h` for the value/def-use substrate and on LLVM ADT containers/iterators for ownership and traversal patterns.

Integration role:
- This header is the central schema consumed by planning, analysis, cost modeling, plan-to-IR lowering, and CFG/dominator utilities.
- Many methods are declaration-only here (`execute`, `computeCost`, cloning, printing), so behavior is split across implementation files but the object model and invariants are fixed here.

Risks:
- Strong invariant pressure: many asserts assume exact parentage, unique predecessor/successor membership, PHI ordering, correct mask placement, and recipe/result type setup.
- Some recipes intentionally cannot execute and must be expanded/decomposed first (`VPWidenIntOrFpInductionRecipe`, `VPExpressionRecipe`, `VPExpandSCEVRecipe`, several EVL clones), so pass ordering matters.
- Type migration is incomplete: `getScalarTypeOrInfer` is a temporary fallback, meaning some recipes rely on analysis rather than intrinsic typing.
- Several `computeCost` methods still return `0` with TODOs, so consumers must tolerate partial cost-model coverage.
- `VPIRFlags` packed-union logic is space-efficient but brittle if new flag kinds or opcode mappings are added inconsistently.

Study notes:
- Read this as three layers: CFG (`VPBlockBase`/regions), recipe/value graph (`VPRecipeBase` subclasses), then plan container (`VPlan`).
- The execution model is “plan recipes generate IR later”; many classes encode transformation intent rather than immediate IR semantics.
- Header PHI recipes and reduction style (`RdxOrdered`, `RdxInLoop`, `RdxUnordered`) are especially important for tail folding and in-loop reductions.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.cpp`
Purpose: concrete analyses over VPlan, mainly scalar type inference, ephemeral-recipe discovery, recipe-level dominance, and register-usage estimation.

Important symbols/configuration:
- `VPTypeAnalysis::inferScalarType*` handles recipe-specific scalar type derivation for `VPBlendRecipe`, `VPInstruction`, `VPWidenRecipe`, and `VPReplicateRecipe`, with a cached bottom-up/top-down scheme.
- `TypeSwitch` in `inferScalarType` dispatches across VPlan recipe families; some values are expected to already carry scalar types.
- `collectEphemeralRecipesForVPlan` marks recipes reachable backward from `llvm.assume`-like replicated intrinsics when all users stay ephemeral and no side effects exist.
- `VPDominatorTree::properlyDominates` refines block dominance with intra-block recipe order.
- `calculateRegisterUsageForPlan` estimates live interval pressure per VF using reverse post-order over the vector loop region, `VPTypeAnalysis`, target register classes, and scale-factor-aware vector widths.

Dependencies:
- Uses `VPlanCFG.h` deep traversal/RPO behavior, `VPlanPatternMatch` for assume matching, `VPlanHelpers`/`VPlanDominatorTree`, `ScalarEvolution`, `TargetTransformInfo`, and IR pattern match support.
- Relies on helper predicates such as `vputils::onlyScalarValuesUsed` and `vputils::getVFScaleFactor`.

Integration role:
- Feeds optimization heuristics: type info for recipes lacking intrinsic type storage, ephemeral cleanup eligibility, dominance checks for transforms, and register pressure estimates for VF selection/costing.
- Register usage logic explicitly ties VPlan-level liveness to target register-class costs.

Risks:
- Type inference is assert-heavy and incomplete by design; unsupported opcodes hit `llvm_unreachable`, so adding new recipe/opcode forms requires updating this file.
- Several inference paths assume homogeneous operand types or specific operand positions, especially for `VPInstruction` custom opcodes and replicated calls/selects.
- Register-usage estimation is approximate: it ignores some non-recipe live-ins, skips artificial values, and treats several cases as scalar-only based on helper predicates.
- Live interval construction depends on traversal order and implicit uses, including special handling for `VPWidenIntOrFpInductionRecipe` at loop exit.

Study notes:
- The type analysis reveals which recipes are considered “typed by construction” versus inferred later.
- The register-pressure algorithm is interval-based, not SSA-precise; focus on how `OpenIntervals`, `Ends`, loop invariants, and scaled VF adjustments interact.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.h`
Purpose: public declarations for VPlan analyses: scalar type inference, ephemeral recipe collection, and register-usage/spill-cost estimation.

Important symbols/configuration:
- `VPTypeAnalysis` owns a `DenseMap<const VPValue *, Type *>` cache plus `LLVMContext`/`DataLayout` references from a `VPlan`.
- `collectEphemeralRecipesForVPlan` exposes the assume-only recipe discovery API.
- `VPRegisterUsage` stores `LoopInvariantRegs` and `MaxLocalUsers` keyed by target register-class ID and exposes `spillCost`.
- `calculateRegisterUsageForPlan` returns one `VPRegisterUsage` per candidate VF.

Dependencies:
- Includes `VPlan.h`, `TargetTransformInfo`, `DataLayout`, `Type`, and LLVM ADTs for maps/sets.
- Forward declarations keep most recipe/value classes opaque; implementation details stay in the `.cpp`.

Integration role:
- This is the analysis-facing contract for vectorizer passes and cost models that need VPlan type or register-pressure information.
- The API shape implies analyses are cheap to construct around a `VPlan`, but type caches are invalidated by VPlan mutation.

Risks:
- The header explicitly warns that `VPTypeAnalysis` caches become stale after plan modifications.
- Register-usage output is target-register-class keyed, so consumers must interpret it with the same `TTI` assumptions used during calculation.

Study notes:
- This header is thin but useful as the index of supported VPlan analyses.
- The separation between `LoopInvariantRegs` and `MaxLocalUsers` is important: unrolling affects them differently.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanCFG.h`
Purpose: graph-traits and traversal utilities for VPlan CFGs, including region-aware deep traversal and shallow traversal that treats regions opaquely.

Important symbols/configuration:
- `VPHierarchicalChildrenIterator<BlockPtrTy, Forward>` is the key abstraction. It makes a region expose only its entry on forward traversal or only its exiting block on reverse traversal, while exit/entry blocks implicitly inherit enclosing-region outgoing edges.
- `VPBlockDeepTraversalWrapper` and `VPBlockShallowTraversalWrapper` select traversal semantics.
- `GraphTraits` specializations exist for deep wrappers, shallow wrappers, `VPBlockBase*`, `Inverse<VPBlockBase*>`, and `VPlan*`.
- Utility helpers:
  - `vp_depth_first_shallow`
  - `vp_depth_first_deep`
  - `vp_rpo_plain_cfg_loop_body`

Dependencies:
- Built on `VPlan.h`, `VPlanUtils.h`, and LLVM graph/iterator infrastructure (`GraphTraits`, `DepthFirstIterator`, `PostOrderIterator`).

Integration role:
- Supplies the traversal semantics used by generic LLVM graph algorithms, including dominance and analyses that must respect hierarchical regions.
- The deep traversal rule is specifically tuned so reverse post-order visits all blocks inside a region before successors outside the region.

Risks:
- Traversal behavior depends on subtle region invariants: entry/exiting blocks, empty successor/predecessor handling via climbing to parents, and special treatment of exit blocks.
- `vp_rpo_plain_cfg_loop_body` assumes a pre-region/plain VPlan loop shape and derives `Middle` structurally; misuse on transformed CFGs would be fragile.
- The implicit successor/predecessor inheritance for region boundaries is non-obvious and can surprise new analyses if they expect raw local CFG edges only.

Study notes:
- Distinguish “deep” traversal from `GraphTraits<VPBlockBase*>`: both use hierarchical children, but the wrappers communicate intent and are used by analyses differently.
- If an analysis needs region contents before external continuation, use the deep traversal utilities; if it wants region blocks as opaque nodes, use shallow traversal or plain block graph traits.
