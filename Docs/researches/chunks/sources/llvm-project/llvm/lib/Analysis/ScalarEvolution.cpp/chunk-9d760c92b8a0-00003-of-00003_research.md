## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

Partial chunk covering ScalarEvolution trip-count solving, cache lifetime, verification, pass integration, predicates, predicated SCEV, and loop guard rewriting.

**Purpose:** Implements core pieces of LLVM’s Scalar Evolution analysis: deriving loop backedge/exit counts, reasoning about add recurrences, preserving and invalidating SCEV caches, printing/verifying analysis results, and applying runtime predicates/loop-entry guards to refine expressions.

**Important symbols and behavior:**

- `ScalarEvolution::howManyLessThans(...)` computes exit limits for `<` loop conditions involving affine add recurrences. It handles signed/unsigned comparisons, no-wrap reasoning, positive/unknown strides, finite-loop assumptions, invariant and non-invariant RHS, pointer-to-int conversion, symbolic max counts, and predicated addrec conversion.
- `ScalarEvolution::howManyGreaterThans(...)` handles `>` conditions for decreasing IVs by negating the step. It is marked with a FIXME about possible overflow in the final formula.
- `SCEVAddRecExpr::getNumIterationsInRange(...)` solves constant add recurrence iteration counts inside a `ConstantRange`, supporting affine and some quadratic recurrences.
- `SCEVAddRecExpr::getPostIncExpr(...)` explicitly builds a post-increment addrec rather than relying on generic simplification.
- `ScalarEvolution::{containsUndefs, containsErasedValue, getElementSize}` provide utility checks and load/store element sizing.
- `SCEVCallbackVH` hooks deleted/RAUW values to invalidate SCEV mappings.
- `ScalarEvolution` constructor/destructor/move constructor manage analysis dependencies, guard detection, uniqued SCEVs, unknown values, and memoized state.
- `PrintLoopInfo`, `ScalarEvolution::print`, and stream operators for dispositions implement human-readable analysis dumps.
- `getLoopDisposition` / `computeLoopDisposition` classify SCEVs as loop invariant, uniform, computable, or variant.
- `getBlockDisposition` / `computeBlockDisposition` classify whether SCEVs dominate blocks.
- `forgetBackedgeTakenCounts`, `forgetMemoizedResults`, and `forgetMemoizedResultsImpl` invalidate cached ranges, dispositions, values-at-scopes, BE counts, fold caches, and dependency users.
- `verify()` rebuilds a fresh `ScalarEvolution` and compares cached trip counts, value mappings, users, dispositions, fold caches, and constant multiple cache integrity.
- New PM integration appears through `ScalarEvolutionAnalysis::run`, `ScalarEvolutionVerifierPass`, `ScalarEvolutionPrinterPass`, and `invalidate`.
- Legacy PM integration appears through `ScalarEvolutionWrapperPass`.
- Predicate infrastructure includes `SCEVComparePredicate`, `SCEVWrapPredicate`, `SCEVUnionPredicate`, `SCEVPredicateRewriter`, and `PredicatedScalarEvolution`.
- `LoopGuards` collects dominating assumptions, guards, branch conditions, PHI-derived min/max facts, divisibility facts, and not-equal facts, then rewrites SCEVs using min/max constraints.

**Dependencies visible in the chunk:**

- LLVM IR and analysis types: `Function`, `Value`, `Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `BasicBlock`, `Loop`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`.
- LLVM SCEV expression hierarchy: `SCEV`, `SCEVAddRecExpr`, `SCEVUnknown`, `SCEVConstant`, min/max SCEVs, extend/truncate SCEVs, `SCEVCouldNotCompute`.
- LLVM utility infrastructure: `APInt`, `ConstantRange`, `SmallVector`, `SmallPtrSet`, `DenseMap`, `FoldingSetNodeID`, `CallbackVH`, `raw_ostream`, pattern matchers, pass manager APIs.
- Intrinsics: `llvm.experimental.guard`.
- Analysis validity depends on `AssumptionAnalysis`, `DominatorTreeAnalysis`, and `LoopAnalysis`.

**Integration role:**

This chunk is central to LLVM loop optimization. It provides trip-count information used by transforms that need loop bounds, proves predicates from guards/assumptions, supports runtime loop versioning through predicated SCEV, and exposes both new and legacy pass manager entry points. The verification logic protects downstream transforms from stale ScalarEvolution state after IR mutation.

**Risks and edge cases:**

- Trip-count formulas are highly sensitive to overflow, poison, nowrap flags, stride sign, and loop finiteness. Several paths conservatively return `CouldNotCompute`.
- `howManyGreaterThans` explicitly notes a possible overflow FIXME.
- Unknown or zero stride handling relies on strong assumptions: finite loop, no abnormal exits, sole controlling exit, and sometimes invariant RHS.
- Pointer SCEVs are preserved for guard checks but converted for arithmetic; failed lossless conversion aborts computation.
- Predicate conversion must avoid adding predicates known false and rejects wrap predicates from outer loops.
- Cache invalidation is complex: missed dependency tracking can leave stale ranges, dispositions, BE counts, or value mappings.
- `LoopGuards` intentionally limits recursive condition collection depth for compile-time reasons, so precision is bounded.
- Rewrite preservation of NUW/NSW is guarded by range containment checks; incorrect preservation would be unsound.

**Study notes:**

- Read `howManyLessThans` as a layered proof: find affine IV, prove usable stride/no-wrap facts, normalize pointer/integer arithmetic, compute exact count if possible, otherwise compute max bounds.
- Distinguish exact backedge count, constant max backedge count, and symbolic max backedge count; `ExitLimit` carries all three plus predicates.
- `LoopDisposition` answers “how does this SCEV vary with respect to a loop?” while `BlockDisposition` answers “is this SCEV available/dominating at a block?”
- Predicated SCEV is LLVM’s mechanism for saying “this expression has this simpler addrec form if runtime predicates hold.”
- Loop guard rewriting converts dominating facts like `x < C`, `x >= C`, `x != y`, and `x % k == 0` into constrained SCEV forms such as min/max expressions or aligned multiples.
