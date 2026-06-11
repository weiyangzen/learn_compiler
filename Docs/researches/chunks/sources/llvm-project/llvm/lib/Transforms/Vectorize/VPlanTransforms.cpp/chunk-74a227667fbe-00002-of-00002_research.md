## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp`

This chunk implements several VPlan transformation decisions in LLVM’s loop vectorizer: partial reductions, memory widening, scalarization, call widening, and conversion of eligible gathers into VP strided loads. It is a decision-heavy part of vectorization planning: it inspects existing VPlan recipes, consults cost/type/SCEV analyses, clamps the valid VF range, and replaces generic `VPInstruction`s with more specific recipes.

Important symbols visible here:

- `getScaledReductions(...)`: walks a reduction chain backward from the reduction result to the `VPReductionPHIRecipe`, collecting `VPPartialReductionChain` links when operands match extend/multiply patterns and the PHI type is a known scalar multiple of the extended source type.
- `VPlanTransforms::createPartialReductions(...)`: groups valid partial-reduction chains by reduction PHI, validates users and profitability, then calls `transformToPartialReduction(...)`.
- `VPlanTransforms::makeMemOpWideningDecisions(...)`: replaces load/store `VPInstruction`s with final reduction stores, histogram recipes, widened memory recipes, or replicated recipes.
- `VPlanTransforms::makeScalarizationDecisions(...)`: converts vector `VPInstruction`s to single-scalar `VPReplicateRecipe`s when only lane 0 is used and speculation/side-effect constraints allow it.
- `areVFParamsOk(...)` and `findVectorVariant(...)`: validate vector-function ABI mappings against VPlan operands using SCEV and loop-invariance checks.
- `CallWideningDecision` and `decideCallWidening(...)`: choose scalarization, vector intrinsic, or vector library variant by comparing costs.
- `VPlanTransforms::makeCallWideningDecisions(...)`: applies call widening decisions and asserts consistency with legacy call-kind decisions.
- `VPlanTransforms::convertToStridedAccesses(...)`: identifies non-consecutive widen loads whose address is an affine add-rec with constant stride, checks target profitability/legalization, and replaces them with `experimental_vp_strided_load`.

Key dependencies and APIs:

- VPlan recipe classes: `VPInstruction`, `VPWidenRecipe`, `VPWidenCastRecipe`, `VPReductionPHIRecipe`, `VPWidenLoadRecipe`, `VPWidenGEPRecipe`, `VPReplicateRecipe`, `VPWidenCallRecipe`, `VPWidenIntrinsicRecipe`, `VPWidenMemIntrinsicRecipe`, `VPHistogramRecipe`.
- Analysis/cost infrastructure: `VPCostContext`, `VPTypeAnalysis`, `PredicatedScalarEvolution`, `ScalarEvolution`, `TargetTransformInfo`, `LoopVectorizationPlanner::getDecisionAndClampRange`.
- LLVM matching utilities: `match`, `m_Select`, `m_APInt`, `m_scev_AffineAddRec`, `m_scev_APInt`, `m_SpecificLoop`, `m_ComputeReductionResult`.
- Vector function ABI support: `VFDatabase`, `VFInfo`, `VFParameter`, `VFParamKind`.
- IR concepts: `InstructionCost`, `ElementCount`, `TypeSize`, `Intrinsic::ID`, `CallInst`, `Function`, `Align`.

Integration role:

This code sits between initial VPlan construction and later lowering/code generation. It specializes abstract plan operations into target- and VF-sensitive recipes. Several functions mutate the plan directly by inserting replacement recipes before old instructions, redirecting uses, and erasing the original recipe. The `VFRange` is repeatedly clamped so later planning stages only consider VFs for which the selected transformation remains valid and profitable.

Notable constraints and risks:

- Partial reductions are only formed when all links in a chain are valid; any invalid extend use, mismatched scale factor, unsupported user, unprofitable VF, or sunk-store use clears the whole chain.
- `matchExtendedReductionOperand` logic visible here is restrictive: multiply/fmul patterns require the LHS to be an extend, RHS to be an extend or extendable integer constant, and outer/inner extend kinds to agree when folding.
- User validation is strict because extends are intended to be lowered together with the partial reduction; external users would leave type/scale inconsistencies.
- `makeScalarizationDecisions` only rewrites operations without side effects, with safe mask removal, and where only first lane is used. It deliberately avoids induction increments to preserve later canonical-IV cleanup.
- Call widening decisions depend on cost comparisons and vector ABI metadata. Parameter validation for OpenMP uniform/linear mappings relies on SCEV shape; unsupported parameter kinds fail.
- `makeCallWideningDecisions` mutates the shared `Ops` vector for masked vector variants by appending mask and callee operands, so the decision path must keep argument ordering consistent with recipe expectations.
- `convertToStridedAccesses` currently handles only non-consecutive loads through `VPWidenGEPRecipe` with constant affine stride. Visible TODOs exclude stores, reverse accesses, uniform gather/scatter, interleaves, and non-constant loop-invariant strides.
- Strided-load conversion invalidates legacy widening decisions for the replaced load, indicating transitional coupling with older cost accounting.
- `Step->getSExtValue()` assumes the stride fits the host integer representation used by `getSExtValue`; behavior for very wide constants is not addressed in this chunk.

Study notes:

- Track the distinction between “decision” and “rewrite”: most functions first test validity/profitability across `VFRange`, then rewrite recipes only after the range has been clamped.
- `ElementCount VF` is central: every transformation must be stable across the remaining VF range, not just profitable for one VF.
- Partial reductions combine type reasoning, recurrence structure, user graph validation, and target cost. Reading `VPPartialReductionChain`, `ExtendedReductionOperand`, and `getPartialReductionLinkCost` would clarify the exact lowering contract.
- Call widening has three competing paths: scalar replication, LLVM vector intrinsic, and ABI-provided vector function. The chosen path is cost-driven but also constrained by masks and parameter semantics.
- The strided-load transform is a good example of VPlan/SCEV integration: SCEV proves the address pattern, VPlan builders materialize base/offset/vector pointer recipes, and TTI decides legality/profitability.
