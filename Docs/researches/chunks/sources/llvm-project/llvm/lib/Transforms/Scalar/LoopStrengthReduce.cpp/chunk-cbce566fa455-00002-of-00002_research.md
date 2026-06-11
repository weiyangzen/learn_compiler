## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp`

This chunk covers the final orchestration of Loop Strength Reduction (LSR), with emphasis on preserving debug variable locations after LSR rewrites or removes induction-variable-related values.

Important symbols and flow:

- `DbgGatherSalvagableDVI(...)`: scans loop blocks for `DbgVariableRecord`s that are `dbg.value` or `dbg.assign`, skips kill locations, and caches location operands plus their `ScalarEvolution` SCEVs in `DVIRecoveryRec`.
- `SalvageDVI(...)`: rewrites debug locations when original location operands were optimized away. It builds new location op lists and DIExpression fragments using `SCEVDbgValueBuilder`.
- `DbgRewriteSalvageableDVIs(...)`: derives an iteration-count expression from the post-LSR induction PHI and applies salvage attempts to cached debug records.
- `GetInductionVariable(...)`: prefers PHI IVs created by `ScalarEvolutionExpander` via `LSRInstance::getScalarEvolutionIVs()`, falling back to affine PHIs in the loop header.
- `ReduceLoopStrength(...)`: central driver. It gathers debug salvage candidates, runs `LSRInstance`, deletes dead PHIs, optionally folds congruent IVs, rewrites loop exit values, then attempts debug salvage.
- `LoopStrengthReduce::runOnLoop(...)` and `LoopStrengthReducePass::run(...)`: legacy and new pass manager entry points.
- Pass registration uses `INITIALIZE_PASS_*` and declares dependencies on TTI, dominator tree, scalar evolution, IV users, loop info, and loop simplify.

Key configuration/controls visible here:

- `EnablePhiElim` gates congruent IV replacement.
- `UnusedIndVarInLoop` is passed to `rewriteLoopExitValues`.
- `MaxSCEVSalvageExpressionSize` bounds debug salvage expression complexity.
- `LLVM_ENABLE_ABI_BREAKING_CHECKS` enables `Rewriter.setDebugType(DEBUG_TYPE)`.

Dependencies and integration:

- Heavily depends on LLVM loop analyses: `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `IVUsers`, `TargetTransformInfo`, `TargetLibraryInfo`, `AssumptionCache`, and optionally `MemorySSA`.
- Uses `SCEVExpander` for IV rewriting and exit-value materialization.
- Uses `MemorySSAUpdater` when `MemorySSA` is available, preserving MemorySSA in the new PM result.
- Integrates with debug-info infrastructure through `DbgVariableRecord`, `DIExpression`, `DW_OP_LLVM_arg`, weak value handles, and recovery records.

Risks and edge cases:

- Debug salvage is intentionally conservative: any erased/undef SCEV operand, non-SCEVable type, oversized expression, non-affine IV, or missing suitable IV can abandon salvage.
- The location-op remapping logic depends on keeping `DW_OP_LLVM_arg` indices consistent after inserting the LSR induction variable at index 0.
- `GetInductionVariable` casts `WeakVH` entries from `getScalarEvolutionIVs()` to `PHINode`, relying on the stated invariant that generated IVs are PHIs.
- The final salvage loop iterates over `LI`, not just the current loop parameter, so the precise interaction with nested loops depends on `LoopInfo` contents visible outside this chunk.
- Salvage failure does not appear to mark the transform as changed or failed; it only affects debug preservation.

Study notes:

- The main optimization is performed by `LSRInstance`; this chunk mainly shows setup, cleanup, pass plumbing, and debug-info repair.
- Debug preservation works by caching original SCEVs before LSR mutates IR, then reconstructing variable locations afterward from a surviving induction variable plus either constant offsets or iteration-count expressions.
- Cleanup after LSR happens in several phases: dead PHI deletion, optional congruent IV folding, loop-exit value rewriting, and dead instruction deletion with MemorySSA updates when available.
