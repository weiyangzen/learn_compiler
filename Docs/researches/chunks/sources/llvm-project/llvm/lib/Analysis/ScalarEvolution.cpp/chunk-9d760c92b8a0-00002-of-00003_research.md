## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

This chunk implements major parts of LLVM ScalarEvolution’s range analysis, SCEV construction, loop trip-count computation, loop-exit reasoning, cache invalidation, and predicate implication logic. It is core optimizer analysis code: many later loop/vectorization/canonicalization decisions depend on these routines being conservative, termination-safe, and precise enough.

Key visible symbols and responsibilities:

- `getRangeRefIter()` / `getRangeRef()` compute `ConstantRange`s for SCEVs with unsigned or signed hints, caching in `UnsignedRanges` / `SignedRanges`. They handle constants, casts, add/mul/udiv, add recurrences, min/max SCEVs, unknown IR values, PHIs, vscale, metadata ranges, known bits, sign bits, pointer dereferenceable/alignment facts, and recurrence-derived ranges.
- `RangeRefPHIAllowedOperands()` prevents recursive PHI range analysis from entering cycles. It permits select-like PHIs and operands dominated by the PHI, but is deliberately conservative.
- `getRangeForAffineAR()`, `getRangeForAffineNoSelfWrappingAR()`, and `getRangeViaFactoring()` sharpen ranges for affine add recurrences using max backedge counts, no-wrap facts, symbolic bounds, and select-pattern factoring.
- `getNoWrapFlagsFromUB()`, `isSCEVExprNeverPoison()`, and `isAddRecNeverPoison()` decide when IR nowrap/disjoint flags can safely propagate into SCEV flags. These depend on poison/UB reasoning and must-execute style dominance checks.
- `createSCEVIter()`, `getOperandsToCreate()`, and `createSCEV()` construct SCEV expressions iteratively to avoid deep recursion. They cover binary operators, casts, GEPs, PHIs, selects, calls, invokes, and intrinsics such as `abs`, `umin/umax`, `smin/smax`, `uadd_sat`, `usub_sat`, `vscale`, `annotation`, and `start_loop_iterations`.
- Trip-count APIs include `getTripCountFromExitCount()`, small constant trip count/multiple helpers, `getExitCount()`, `getBackedgeTakenCount()`, predicated variants, and `BackedgeTakenInfo` accessors.
- `computeBackedgeTakenCount()`, `computeExitLimit()`, `computeExitLimitFromCond*()`, `computeExitLimitFromICmp()`, and switch/shift helpers derive exact, symbolic max, and constant max loop exit counts from branch conditions.
- `howFarToZero()`, `howFarToNonZero()`, `howManyLessThans()`, and related helpers solve common loop-exit forms, including affine equations modulo bitwidth, unit strides, no-self-wrap recurrences, and quadratic add recurrences.
- Cache invalidation is handled by `forgetAllLoops()`, `forgetLoop()`, `forgetTopmostLoop()`, `forgetValue()`, `forgetLcssaPhiWithNewPredecessor()`, and disposition-specific invalidation.
- Predicate reasoning is implemented through `SimplifyICmpOperands()`, `isKnownPredicate()`, `evaluatePredicate()`, `isLoopBackedgeGuardedByCond()`, `isBasicBlockEntryGuardedByCond()`, `isImpliedCond*()`, range/no-overflow/min-max/addrec-start reasoning, guard/assume scanning, and merge/PHI implication.

Important dependencies visible in this chunk:

- LLVM IR classes: `Value`, `Instruction`, `PHINode`, `BinaryOperator`, `ICmpInst`, `SwitchInst`, `CallBase`, `IntrinsicInst`, `GEPOperator`, `ConstantInt`, `ConstantExpr`.
- Analysis infrastructure: `DominatorTree DT`, `LoopInfo LI`, `AssumptionCache AC`, `TargetLibraryInfo TLI`, `DataLayout`.
- Integer/range primitives: `APInt`, `ConstantRange`, `KnownBits`, `ComputeNumSignBits`, `computeKnownBits`.
- SCEV hierarchy and matchers: `SCEVAddRecExpr`, `SCEVUnknown`, `SCEVConstant`, `SCEVNAryExpr`, cast/min/max expressions, `m_scev_*` patterns.
- Control flags/configuration visible here include `RangeIterThreshold`, `UseExpensiveRangeSharpening`, `EnableFiniteLoopControl`, `VerifyIR`, `MaxBruteForceIterations`, `MaxConstantEvolvingDepth`, and `MaxSCEVOperationsImplicationDepth`.

Integration role:

- This code is the bridge between LLVM IR facts and abstract SCEV facts. It translates IR expressions into SCEV form, uses SCEV to reason about ranges and loop exits, and feeds trip counts and predicates back into range/no-wrap reasoning.
- It is tightly coupled to loop optimization correctness: backedge counts, no-wrap flags, and predicate implications can enable stronger transforms, but wrong answers would miscompile.
- The invalidation paths show this analysis is cached aggressively and must be explicitly forgotten when loop structure, values, PHIs, or LCSSA shape change.

Main risks and correctness sensitivities:

- Infinite recursion and compile-time blowups are recurring hazards. The code uses iterative construction, depth limits, pending sets, conservative PHI filtering, and reentrancy guards.
- Poison/UB reasoning is subtle. Propagating NSW/NUW into SCEV requires proving the defining instruction executes whenever the SCEV value is relevant.
- Bitwidth handling is critical around pointer casts, shift counts, APInt extension/truncation, vscale, signed vs unsigned ranges, and quadratic/linear equation solving.
- Exact, symbolic maximum, and constant maximum trip counts have different semantics. Mixing them incorrectly would overstate loop bounds.
- Predicate implication relies on dominance, assumes, guards, loop latch structure, and available-at-loop-entry checks; each is a source of precision and potential unsoundness.
- Several paths intentionally return `CouldNotCompute` or full ranges to preserve correctness when proof conditions are not met.

Study notes:

- Read this chunk as three intertwined systems: SCEV construction, range/trip-count analysis, and predicate implication.
- The code prefers conservative failure over speculative inference; many helper functions are designed to bail out when dominance, bitwidth, no-wrap, or loop-shape assumptions are not provable.
- `ConstantRange` is the central abstraction for narrowing values, while `APInt` operations encode modular integer arithmetic precisely.
- PHI handling is especially important: PHIs can be add recurrences, select-like expressions, constant-evolving values, or opaque unknowns depending on loop shape and safety checks.
