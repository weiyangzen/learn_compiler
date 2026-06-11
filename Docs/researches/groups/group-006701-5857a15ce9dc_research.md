## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanConstruction.cpp`
- Purpose: builds the initial plain-CFG `VPlan` from loop IR, then incrementally rewrites it into the vectorizer’s working skeleton with canonical IVs, loop regions, scalar fallback wiring, recurrence/reduction recipes, tail-folding support, early-exit handling, and specialized reduction transforms.
- Core builder: `PlainCFGBuilder` owns `Plan`, a `VPBuilder`, `BB2VPBB`, `IRDef2VPValue`, and delayed-fix state for header phis. `buildPlainCFG()` creates VP basic blocks in loop RPO, mirrors predecessor/successor order from IR, materializes VP instructions, then fixes header/exit phi operands once all blocks exist.
- Important construction details:
  - `getOrCreateVPOperand()` treats non-loop or non-instruction defs as live-ins via `Plan->getOrAddLiveIn`.
  - `createVPInstructionsForVPBB()` has bespoke lowering for conditional branches, switches, phis, casts, and loads; most other IR instructions become generic `createNaryOp(...)`.
  - Loop-versioning alias metadata is preserved for loads/stores through `VPIRMetadata`.
- Skeleton formation: `addInitialSkeleton()` canonicalizes header/latch order, inserts `vector.ph`, `middle.block`, `scalar.ph`, creates trip-count VP values from SCEV, wires scalar resume phis, and inserts extracts for vector live-outs consumed by exits.
- Major transforms in this file:
  - `addCanonicalIVRecipes()` creates the canonical vector IV phi/increment and latch `BranchOnCount`.
  - `createHeaderPhiRecipes()` replaces plain `VPPhi` nodes with induction, reduction, or first-order-recurrence header recipes.
  - `createInLoopReductionRecipes()`, `handleMaxMinNumReductions()`, `handleFindLastReductions()`, and `handleMultiUseReductions()` rewrite specific recurrence/reduction patterns into more codegen-oriented VP recipes.
  - `createLoopRegions()`, `foldTailByMasking()`, `handleEarlyExits()`, `addMiddleCheck()`, and iteration-check helpers reshape control flow around vector/scalar execution.
- Key dependencies: `VPlan`, `VPlanCFG`, `VPlanDominatorTree`, `VPlanPatternMatch`, `VPlanUtils`, `ScalarEvolution`, `LoopVersioning`, `LoopBlocksRPO`, and LLVM IR analyses like dereferenceability checks.
- Integration role: this is the main “IR loop -> structured VPlan” bridge for loop vectorization. Later costing, legality-sensitive transforms, and code generation depend on the canonical block/phi ordering and recipe kinds established here.
- Risks:
  - Many transforms are order-sensitive and rely on predecessor ordering matching IR; phi operand swapping/canonicalization is easy to break.
  - Several paths assume single-def recipes, two-operand header phis, or specific pattern shapes and bail out or assert otherwise.
  - Tail-folding and recurrence rewrites mutate uses aggressively; incorrect dominance or insertion points would silently corrupt VPlan semantics.
  - Some TODOs mark known gaps: debug intrinsic modeling, better fixed-order recurrence representation, stronger VPlan-only legality detection.
- Study notes: read in this order: `PlainCFGBuilder` -> `canonicalHeaderAndLatch`/`createLoopRegion` -> `addInitialSkeleton` -> `createHeaderPhiRecipes` -> reduction-specialization helpers -> tail/early-exit handling. The repeated use of `VPlanPatternMatch` is a good map of expected VPlan idioms.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanDominatorTree.h`
- Purpose: adapts LLVM’s generic dominator/post-dominator infrastructure to `VPBlockBase` so VPlan CFG transforms can ask dominance questions without lowering back to IR.
- Important symbols:
  - `DomTreeNodeTraits<VPBlockBase>` defines VPlan entry/parent hooks for generic dom-tree construction.
  - `VPDominatorTree : DominatorTreeBase<VPBlockBase, false>` recalculates from a `VPlan` and exposes block-level `properlyDominates`; it also declares a recipe-level overload.
  - `VPPostDominatorTree` is the post-dominator analogue.
  - `VPDomTreeNode` plus `GraphTraits` specializations enable traversal/printing utilities over the dom tree.
- Dependencies: `VPlan.h`, `VPlanCFG.h`, `llvm/IR/Dominators.h`, `GenericDomTree.h`, and `GenericDomTreeConstruction.h`.
- Integration role: used directly by construction/predication logic to canonicalize headers/latches, sink/hoist recurrence users, detect reusable block masks, and reason about structured loop regions entirely in VPlan space.
- Risks:
  - This header only promises recipe-level dominance via a custom overload; callers must understand the distinction between block dominance and intra-block recipe order.
  - Analysis is for “a single level” of VPlan H-CFG; nested-region assumptions need care.
- Study notes: pair this with the uses in `VPlanConstruction.cpp` and `VPlanPredicator.cpp`; those call sites reveal the intended semantics more clearly than this declaration-only header.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanHelpers.h`
- Purpose: central utility header for VPlan execution, cost modeling, printing, lane abstraction, and assorted helper types used across vectorization planning and lowering.
- Important symbols/configuration:
  - `getRuntimeVF()` and `VFRange` encode vectorization-factor handling for fixed and scalable vectors.
  - `VPLane` abstracts lane addressing, including scalable “last subvector” addressing via `Kind::{First, ScalableLast}` and runtime lane expression generation.
  - `VPTransformState` is the main codegen state carrier: VP-to-IR value maps, scalar/vector caches, CFG construction state (`VPBB2IRBB`, `DTU`), `LoopInfo`, `AssumptionCache`, `IRBuilderBase`, `VPTypeAnalysis`, and `VPDominatorTree`.
  - `VPCostContext` packages TTI/TLI/cost-model/PSE context and helpers for cost queries, scalarization overhead, masking hacks, and call widening state.
  - `VPSlotTracker` and `VPlanPrinter` support stable/debug-friendly printing of VP values and plans.
  - `canConstantBeExtended()` exposes a legality helper for partial-reduction extension handling.
- Dependencies: broad coupling to `VPlanAnalysis`, `VPlanDominatorTree`, LLVM cost-model APIs, debug info, `ModuleSlotTracker`, loop analyses, and TTI structures.
- Integration role: this header is the glue between abstract VPlan transforms and concrete output IR generation/costing/debugging. `VPTransformState` in particular is the execution-time state model for interpreting a VPlan.
- Risks:
  - `VPTransformState` caches scalar/vector values by `VPValue*`; correctness depends on stable recipe/value identities across transforms.
  - `VPLane::mapToCacheIndex()` packs scalable “last lanes” into an alternate index space; misuse would alias cached scalars.
  - This header is high fan-in: changes here can affect analysis, printing, costing, and codegen simultaneously.
- Study notes: the most operational pieces are `VPLane` and `VPTransformState`; the rest is infrastructure. For understanding generated IR, study how scalar and vector values are stored/retrieved and how CFG state is tracked.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPatternMatch.h`
- Purpose: provides a VPlan-native pattern-matching DSL, modeled after LLVM IR matchers, for recognizing VP recipes/values during VPlan transforms.
- Important symbols:
  - Generic entry points: `match(...)`, `match_fn(...)`.
  - Value matchers: `m_VPValue`, `m_VPIRValue`, `m_Specific`, `m_Deferred`, constant matchers (`m_SpecificInt`, `m_ZeroInt`, `m_One`, `m_False`, `m_True`, `m_APInt`, `m_ConstantInt`, `m_Poison`).
  - Recipe/operator matchers are built from `Recipe_match` and friends, covering VP instructions plus widening/replication forms for arithmetic, casts, compares, selects, GEPs, branch ops, reductions, extracts, logical ops, intrinsics, loads/stores, derived IVs, etc.
  - Specialized helpers include `matchFindIVResult`, `m_CanonicalIV`, `m_MaskedLoad`, `m_MaskedStore`, `m_Intrinsic`, `m_OneUse`, and GEP binding helpers.
- Dependencies: `VPlan.h` plus `llvm/Support/PatternMatchHelpers.h`; it also assumes many concrete VP recipe classes and opcodes.
- Integration role: this is the recognition layer used heavily by VPlan transforms. In the provided subset, `VPlanConstruction.cpp` and `VPlanPredicator.cpp` rely on it to identify recurrence, reduction, branch, extract, select, and IV patterns succinctly.
- Risks:
  - Many matchers intentionally accept multiple recipe classes with similar semantics; this is powerful but can hide mismatches if a new recipe class is introduced and not covered.
  - Some matchers accept masked instructions by ignoring the trailing mask operand only in specific cases; callers need to know which abstractions are mask-aware.
  - `m_Specific` vs `m_Deferred` is a subtle footgun when the same match expression binds and reuses a value.
- Study notes: `Recipe_match` is the core abstraction. Once that template is clear, most helpers are thin aliases encoding canonical VPlan idioms. The file is best read as a vocabulary reference for transform code.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPredicator.cpp`
- Purpose: if-converts VPlan loop CFG into masked straight-line form by computing edge/block masks, replacing non-header phis with blends, masking instructions, and then linearizing the loop body.
- Core class: `VPPredicator` owns a `VPBuilder`, `VPDominatorTree`, `VPPostDominatorTree`, and caches for edge masks and block-entry masks. This avoids recomputing recursive predicates and keeps recipe growth manageable.
- Important logic:
  - `createEdgeMask()` derives an edge predicate from the source block mask and terminator semantics. Conditional branches use the branch condition or its negation; switches delegate to `createSwitchEdgeMasks()`. Logical masking uses `createLogicalAnd` to avoid poison-triggered UB from bitwise `and`.
  - `createBlockInMask()` ORs unique incoming edge masks, but reuses the immediate dominator’s mask when the block post-dominates it.
  - `createSwitchEdgeMasks()` groups cases by destination, ORs same-destination compares, and synthesizes the default mask as the negation of all non-default conditions.
  - `convertPhisToBlends()` replaces non-header `VPPhi` recipes with `VPBlendRecipe`s; degenerate all-equal/non-poison phis are simplified away.
- Entry transform: `VPlanTransforms::introduceMasksAndLinearize()` skips outer-loop VPlans, traverses the vector-loop region in reverse post-order, computes masks, applies them to `VPInstruction`s, removes multi-successor terminators, disconnects CFG edges, and reconnects blocks into a serial chain.
- Dependencies: `VPRecipeBuilder`, `VPlanCFG`, `VPlanDominatorTree`, `VPlanPatternMatch`, `VPlanUtils`, and LLVM post-order traversal utilities.
- Integration role: this is the bridge from structured CFG VPlan to a predicated/linearized form suitable for later vector code generation when control flow must be expressed as masks instead of branches.
- Risks:
  - Correctness depends on mask caching and dominance/post-dominance assumptions; bad reuse would silently predicate blocks incorrectly.
  - Switch handling is more complex than branches and must preserve default-destination semantics, including duplicate-case destinations.
  - Linearization erases branch structure after masks are attached; any later pass expecting original CFG shape would break.
- Study notes: the poison-avoidance comment in `createEdgeMask()` is important. The transform’s mental model is “compute entry masks first, then replace phi merges with masked selects, then flatten control flow.”
