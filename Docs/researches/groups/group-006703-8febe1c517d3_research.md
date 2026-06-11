## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanTransforms.h`
- **Purpose:** Declares the main VPlan-to-VPlan transformation surface for LLVM loop vectorization. It acts as the catalog of construction, legalization, optimization, lowering, and CFG-shaping passes applied to `VPlan`.
- **Important symbols/configuration:**
  - `VPlanTransforms::runPass` wraps pass execution with optional debug printing and validation.
  - CLI/debug controls: `VerifyEachVPlan`, `EnableWideActiveLaneMask`, and in debug/dump builds `VPlanPrintAfterAll`, `VPlanPrintAfterPasses`, `VPlanPrintVectorRegionScope`.
  - Convenience macros: `RUN_VPLAN_PASS`, `RUN_VPLAN_PASS_NO_VERIFY`.
  - `buildVPlan0` defines the initial plain-CFG plan skeleton around the original scalar loop.
- **API surface by role:**
  - Plan construction/shape: `buildVPlan0`, `createLoopRegions`, `dissolveLoopRegions`, `expandBranchOnTwoConds`.
  - Phi/reduction handling: `createHeaderPhiRecipes`, `createInLoopReductionRecipes`, `handleMultiUseReductions`, `handleMaxMinNumReductions`, `handleFindLastReductions`, `createPartialReductions`.
  - Control-flow/tail handling: `handleEarlyExits`, `handleUncountableEarlyExits`, `foldTailByMasking`, `introduceMasksAndLinearize`, `addMiddleCheck`, `addIterationCountCheckBlock`.
  - Unrolling/replication/lane shape: `unrollByUF`, `replicateByVF`, `addActiveLaneMask`, `addExplicitVectorLength`, `convertToVariableLengthStep`.
  - Recipe/lowering pipeline: `convertToAbstractRecipes`, `convertToConcreteRecipes`, `tryToConvertVPInstructionsToVPRecipes`, `makeMemOpWideningDecisions`, `makeCallWideningDecisions`, `makeScalarizationDecisions`.
  - Cleanups/optimizations: `optimize`, `simplifyRecipes`, `cse`, `removeDeadRecipes`, `mergeBlocksIntoPredecessors`, `removeBranchOnConst`.
- **Dependencies/integration:** Depends on core VPlan IR (`VPlan.h`), verifier (`VPlanVerifier.h`), SCEV/PSE, TTI/TLI, loop analysis, and LLVM command-line/debug infrastructure. This header is the orchestration point other vectorizer components call into.
- **Risks/study notes:** This is declarative only, but the breadth of the API shows VPlan is transformed in many staged, stateful steps. Correctness depends heavily on pass ordering, verification, and whether a plan is still plain CFG, region-based, EVL-based, or already partially lowered.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUnroll.cpp`
- **Purpose:** Implements two structural transformations on VPlan: explicit unrolling by unroll factor (`UF`) and scalar/lane replication by vector factor (`VF`).
- **Important symbols:**
  - `UnrollState` owns the unrolling state: `Plan`, `UF`, `VPTypeAnalysis`, `ToSkip`, and `VPV2Parts` mapping original `VPValue`s to per-part clones.
  - Core helpers: `unrollReplicateRegionByUF`, `unrollRecipeByUF`, `unrollHeaderPHIByUF`, `unrollWidenInductionByUF`, `addStartIndexForScalarSteps`.
  - Public entrypoints: `VPlanTransforms::unrollByUF` and `VPlanTransforms::replicateByVF`.
- **How unrolling works:**
  - Part 0 keeps original recipes; parts `1..UF-1` are cloned.
  - Operand remapping is explicit and per-part via `getValueForPart` / `remapOperands`.
  - Header phis are specialized: first-order recurrences are mostly preserved, widened inductions synthesize per-part step recipes, ordered reductions are handled specially.
  - Cleanup removes redundant `CanonicalIVIncrementForPart` recipes and materializes `UF` as a constant use.
- **How VF replication works:**
  - Non-region recipes are cloned lane-by-lane with `cloneForLane`, inserting `extractelement` or scalar equivalents as needed.
  - Replicate regions are dissolved into explicit per-lane CFG with `dissolveReplicateRegion`; scalar VF is a special cheap path.
  - Per-lane scalar phis can be reassembled into vector form through temporary `BuildVector` / `BuildStructVector`, then folded into widen-phi plus `insertelement` chains.
- **Dependencies/integration:** Uses `VPBuilder`, `VPBlockUtils`, pattern matching (`VPlanPatternMatch`), `VPTypeAnalysis`, and utilities from `VPlanTransforms`/`VPlanUtils`. It is a mid-pipeline structural rewrite that assumes VPlan invariants already hold.
- **Risks/study notes:**
  - Many transforms are pattern- and invariant-driven; incorrect operand remapping would silently corrupt def-use chains.
  - Replicate-region dissolution explicitly rejects scalable VFs.
  - Several cases rely on narrow semantic assumptions, e.g. invariant-address stores only needing the last part, or users that consume only first lane/part.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.cpp`
- **Purpose:** Implements reusable VPlan analysis/helpers: lane/part usage queries, SCEV conversion, uniformity checks, address/cost helpers, CFG helpers, and targeted pattern recovery.
- **Important symbols and logic:**
  - Usage predicates: `onlyFirstLaneUsed`, `onlyFirstPartUsed`, `onlyScalarValuesUsed`.
  - SCEV bridging:
    - `getOrCreateVPValueForSCEVExpr` creates live-ins or `VPExpandSCEVRecipe`.
    - `getSCEVExprForVPValue` reconstructs SCEV from VPlan patterns, including arithmetic, casts, intrinsics (`umax/smax/umin/smin/abs`), GEPs, inductions, derived IVs, and scalar IV steps.
    - `VPBuilder::VPSCEVExpander::expand` lowers a small subset of SCEVs back into VP recipes.
  - Mask/uniformity helpers: `isHeaderMask`, `isSingleScalar`, `isUniformAcrossVFsAndUFs`, `findHeaderMask`.
  - CFG/memory helpers: `getFirstLoopHeader`, `getMemoryLocation`, `findCanonicalIVIncrement`, `findComputeReductionResult`, `isUsedByLoadStoreAddress`.
- **Dependencies/integration:** Ties VPlan to `ScalarEvolution`, `PredicatedScalarEvolution`, memory metadata, dominance notions, and vectorizer cost modeling. These helpers are used by both transforms and verification.
- **Notable conservative logic:**
  - `poisonGuaranteesUB` and `propagatesPoisonFromRecipeOp` try to justify SCEV rewrites only when poison would reliably become UB through memory addresses.
  - `getRecipesForUncountableExit` only matches a narrow, load-based pattern for uncountable exits.
  - `isAddressSCEVForCost` allows only loop-invariant or affine/additive address forms suitable for TTI cost queries.
- **Risks/study notes:**
  - `getSCEVExprForVPValue` is intentionally partial; unsupported recipes return `SCEVCouldNotCompute`, so callers must tolerate fallback.
  - Uniformity and mask recognition are heuristic/pattern-based rather than first-class typed properties, so later rewrites can invalidate expectations if patterns change.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.h`
- **Purpose:** Declares the shared VPlan utility API and a low-level CFG manipulation helper class, `VPBlockUtils`.
- **Important symbols:**
  - `vputils` declarations mirror the `.cpp` implementations: SCEV conversion, uniformity checks, header-mask recognition, uncountable-exit matching, memory-location extraction, canonical-IV increment lookup, and reduction-result/header-mask finders.
  - Inline helper `getFlagsFromIndDesc` extracts wrap/fast-math flags from `InductionDescriptor`.
  - Search templates:
    - `findRecipe` does def-use graph search through value-defining recipes.
    - `findUserOf` variants locate matching users or typed users.
- **`VPBlockUtils` role:**
  - Provides structural CFG edits: `insertBlockAfter`, `insertBlockBefore`, `insertTwoBlocksAfter`, `connectBlocks`, `disconnectBlocks`, `reassociateBlocks`, `transferSuccessors`, `insertOnEdge`, `cloneFrom`.
  - Supplies traversal/casting adapters: `blocksOnly`, `blocksAs`.
  - Exposes plain-CFG queries: `blocksInSingleSuccessorChainBetween`, `isHeader`, `isLatch`, `getPlainCFGHeaderAndLatch`, `getPlainCFGMiddleBlock`.
- **Dependencies/integration:** Sits directly on top of `VPlan.h` and `VPlanPatternMatch.h`; nearly every transformation/verifier pass can use it.
- **Risks/study notes:** `VPBlockUtils` is powerful but low-level: most APIs assume blocks are disconnected, share a parent, or have single specific edges. Misuse can break predecessor/successor symmetry that the verifier later enforces.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanValue.h`
- **Purpose:** Defines the core value/use/def model for VPlan, independent of concrete LLVM IR instructions where possible.
- **Important types:**
  - `VPValue`: base node in the VPlan def-use graph; tracks subclass ID, users, and optional underlying IR `Value`.
  - Live-in/symbolic flavors:
    - `VPIRValue` wraps a real IR `Value`.
    - `VPConstantInt` is a typed convenience overlay for constant integers.
    - `VPSymbolicValue` models symbolic quantities like `VF`, `UF`, vector trip count; includes materialization tracking.
  - Recipe-defined values:
    - `VPRecipeValue` base.
    - `VPSingleDefValue` and `VPMultiDefValue`.
  - Region-defined value:
    - `VPRegionValue`, used for region-owned entities like the canonical IV.
  - Graph utilities:
    - `VPUser` owns operands and updates use-lists.
    - `VPDef` owns defined `VPRecipeValue`s.
- **Key behaviors:**
  - `replaceAllUsesWith` / `replaceUsesWithIf` support bulk rewrites during transforms.
  - `getDefiningRecipe`, `getScalarType`, `isDefinedOutsideLoopRegions` are fundamental queries used throughout optimization and verification.
  - `VPSymbolicValue::markMaterialized` intentionally invalidates later user-list access through assertions.
- **Dependencies/integration:** This is the foundational IR substrate for VPlan recipes and transforms. Most files in this subset assume these ownership and use-list semantics are correct.
- **Risks/study notes:**
  - Lifetime invariants are strict: destructors assert that values have no remaining users.
  - Materialized symbolic values are intentionally dangerous to inspect afterward; transforms must replace uses before marking/materializing.
  - `VPUser::setOperand` enforces scalar-type consistency when types are known, which makes type threading important for later passes.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.cpp`
- **Purpose:** Implements `verifyVPlanIsValid`, checking structural, dominance, typing, and recipe-specific invariants for VPlan.
- **Important symbols and checks:**
  - Internal `VPlanVerifier` uses `VPDominatorTree` and `VPTypeAnalysis`.
  - `verifyPhiRecipes` enforces phi clustering at block start, restricts `VPHeaderPHIRecipe` to headers, checks `VPCurrentIterationPHIRecipe` ordering, and limits `VPActiveLaneMaskPHIRecipe` count in non-unrolled plans.
  - `verifyLastActiveLaneRecipe` requires operands to be prefix masks, either header masks or EVL-style monotonic comparisons.
  - `verifyRecipeTypes` checks stored scalar types against operand-derived expectations for selected recipe classes.
  - `verifyVPBasicBlock` checks use-before-def/dominance, `VPIRInstruction` placement, inferred scalar types, and `VPScalarIVStepsRecipe` operand counts.
  - Region/CFG checks: `verifyBlock`, `verifyBlocksInRegion`, `verifyRegion`, `verifyRegionRec`.
- **Integration role:** This is the main correctness gate used by `VPlanTransforms::runPass` when `VerifyEachVPlan` is enabled. It encodes the invariants most transformation code assumes.
- **Notable special cases:**
  - `MaskedCond` users are tolerated before later linearization.
  - Some exit-block uses are permitted when a block contains `MaskedCond`.
  - Plain-CFG top-level loop structure is validated differently from region-based plans.
- **Risks/study notes:**
  - Verification is not purely generic; it bakes in current structural expectations of the vectorizer pipeline.
  - Several exceptions exist for transitional states, so a plan may be “valid” only relative to expected future rewrites.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.h`
- **Purpose:** Declares the public VPlan verification entrypoint.
- **Important symbol:** `verifyVPlanIsValid(const VPlan &Plan)` is exported with `LLVM_ABI_FOR_TEST`, indicating both production use and test visibility.
- **Documented invariant scope:** The header emphasizes region/block structural consistency plus phi-like recipe placement at block start, with `VPBlendRecipe` noted as a current exception.
- **Integration role:** Lightweight API boundary used by transformation code, especially pass wrappers that optionally validate after every VPlan pass.
- **Study notes:** The header is intentionally narrow; most actual invariants live in the `.cpp`, so reading both together is necessary to understand what “valid VPlan” currently means.
