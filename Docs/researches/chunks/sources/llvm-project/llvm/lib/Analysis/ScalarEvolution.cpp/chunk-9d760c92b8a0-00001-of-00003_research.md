## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

**Purpose:** Implements LLVM’s ScalarEvolution analysis core for representing, uniquing, simplifying, and reasoning about scalar expressions, especially loop induction variables and recurrence expressions. This chunk covers SCEV object basics, expression folding/canonicalization, cast and arithmetic simplifiers, min/max modeling, GEP lowering, poison handling, PHI/addrec recognition, select/PHI pattern recognition, and early range/multiple utilities.

**Important symbols/configuration:**
- Global options tune precision vs compile time: `MaxBruteForceIterations`, `MaxSCEVCompareDepth`, `MaxArithDepth`, `MaxCastDepth`, `MaxAddRecSize`, `HugeExprThreshold`, `RangeIterThreshold`, `MaxPhiSCCAnalysisSize`, `UseExpensiveRangeSharpening`, `UseContextForNoWrapFlagInference`.
- `SCEV::computeAndSetCanonical()`, `print()`, `getType()`, `operands()` define common behavior for all SCEV node kinds.
- Factory/canonicalization entry points include `getConstant()`, `getVScale()`, `getAddExpr()`, `getMulExpr()`, `getAddRecExpr()`, `getUDivExpr()`, `getURemExpr()`, `getMinMaxExpr()`, `getSequentialMinMaxExpr()`, and cast builders.
- Expression uniquing is centered on `UniqueSCEVs`, `FoldingSetNodeID`, `SCEVAllocator`, and `SCEVUse`; users are tracked with `registerUser()`.
- Wrap reasoning uses `SCEV::NoWrapFlags`, `StrengthenNoWrapFlags()`, `proveNoWrapViaConstantRanges()`, `proveNoSignedWrapViaInduction()`, `proveNoUnsignedWrapViaInduction()`, and `willNotOverflow()`.
- PHI recognition uses `createSimpleAffineAddRec()`, `createAddRecFromPHI()`, `createAddRecFromPHIWithCasts()`, `SCEVInitRewriter`, `SCEVPostIncRewriter`, `SCEVShiftRewriter`, and `SCEVBackedgeConditionFolder`.
- Poison-aware reuse and sequential min behavior are handled by `SCEVPoisonCollector`, `impliesPoison()`, `getPoisonGeneratingValues()`, and `canReuseInstruction()`.

**Dependencies:** This implementation is tightly integrated with LLVM IR and analyses: `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, `DataLayout`, `ConstantRange`, `ValueTracking`, `InstructionSimplify`, `MemoryBuiltins`, `PatternMatch`, and SCEV-specific expression/pattern headers. It relies heavily on LLVM ADTs such as `SmallVector`, `SmallPtrSet`, `DenseMap`, `FoldingSet`, `APInt`, and `ArrayRef`.

**Integration role:** ScalarEvolution sits between LLVM IR and loop/optimization passes. It converts IR values, GEPs, PHIs, selects, arithmetic ops, casts, min/max idioms, and overflow intrinsics into canonical SCEV expressions. Other passes can then query trip counts, recurrence behavior, pointer offsets, nowrap facts, range facts, poison safety, and expression equivalence. GEPs are lowered into base-plus-offset SCEVs using `DataLayout`; PHIs may become `SCEVAddRecExpr` if loop recurrence structure is proven.

**Risks and subtleties:**
- Compile-time control is a major concern: many transforms are gated by recursion depth, expression-size, inline thresholds, and “tried” sets.
- No-wrap propagation is scope-sensitive. The code repeatedly avoids transferring `nuw`/`nsw` unless dominance, execution, or poison conditions justify it.
- Pointer handling is conservative: non-integral or unstable-representation pointers may return `CouldNotCompute`; pointer subtraction requires matching bases.
- `umin_seq` has special poison semantics and is intentionally not treated like ordinary commutative min/max.
- PHI/addrec recognition temporarily installs symbolic unknowns and must purge memoized results afterward.
- Several transformations depend on exact SCEV pointer identity after uniquing; cache invalidation matters when values are deleted, RAUW’d, or nowrap flags change.
- The chunk ends mid-function in `getRangeForUnknownRecurrence()`, so later range logic is not visible here.

**Study notes:** Read this file as a layered system: first node representation and uniquing, then canonical arithmetic folders, then cast/nowrap/range reasoning, then IR pattern importers. The most important invariant is that SCEVs are canonical, acyclic, uniqued, and comparable by pointer identity. The hardest parts are not the algebraic folds themselves, but proving when flags, casts, pointer arithmetic, and poison behavior can be modeled without changing IR semantics.
