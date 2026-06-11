## `sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp`

This chunk implements mid-level LLVM IR value analysis utilities: identifying pointer bases, proving speculation safety, reasoning about overflow, undef/poison, min/max select idioms, recurrence shapes, implied conditions, and constant ranges. The code is conservative by design: most helpers return “unknown”/`false` when they cannot prove a fact cheaply and safely.

**Important symbols and behavior**

- `getUnderlyingObjects()`, `getUnderlyingObjectAggressive()`, `getUnderlyingObjectsForCodeGen()` trace pointer-producing values through casts, selects, PHIs, and limited `ptrtoint`/arithmetic/`inttoptr` patterns. Loop PHIs are treated carefully using `LoopInfo` to avoid conflating objects that change every iteration.
- `findAllocaForValue()` follows casts, PHIs, selects, zero-offset GEPs, and returned call operands to identify a unique backing `AllocaInst`.
- `isSafeToSpeculativelyExecuteWithOpcode()` encodes which instructions can be moved/speculated. Div/rem require safe constants, loads require dereferenceability/alignment proof, calls require `speculatable`, and terminators/memory/effectful ops are rejected.
- Overflow helpers such as `computeOverflowForUnsignedMul()`, `computeOverflowForSignedAdd()`, `computeOverflowForUnsignedSub()`, and `computeOverflowForSignedSub()` combine `ConstantRange`, `KnownBits`, no-wrap flags, sign-bit counts, dominating conditions, and special algebraic patterns.
- `isOverflowIntrinsicNoWrap()` recognizes guarded uses of `*_with_overflow` intrinsics by checking `extractvalue` users and `DominatorTree` dominance from the no-overflow branch edge.
- Undef/poison analysis is centered around `canCreateUndefOrPoison()`, `canCreatePoison()`, `propagatesPoison()`, `isGuaranteedNotToBeUndefOrPoison()`, `programUndefinedIfUndefOrPoison()`, and `mustExecuteUBIfPoisonOnPathTo()`. These reason about instruction semantics, attributes, metadata, branch/switch conditions, assumptions, and bounded local use scanning.
- Select-pattern matching recognizes integer and floating min/max, clamp forms, abs/nabs, inverted/not-disguised min/max, and min/max-of-min/max forms. Main entry points include `matchSelectPattern()`, `matchDecomposedSelectPattern()`, `getSelectPattern()`, `getMinMaxPred()`, `getMinMaxIntrinsic()`, and inverse/limit helpers.
- `matchSimpleRecurrence()`, `matchSimpleBinaryIntrinsicRecurrence()`, and `matchSimpleTernaryIntrinsicRecurrence()` detect simple PHI recurrences where a PHI feeds a binary or ternary operation that feeds back into the PHI.
- `isImpliedCondition()` and related static helpers prove whether one condition implies another using matching compares, constant ranges, boolean `and`/`or`/`select`, same operands, signed/unsigned relation rules, and a cheap dominating predecessor branch check.
- `computeConstantRange()` derives integer ranges from constants, binary operators, intrinsics, selects, truncs, FP-to-int casts, argument/call range attributes, range metadata, `frexp`, and applicable `llvm.assume`.
- `findValuesAffectedByCondition()` identifies values whose known bits/ranges/FP class may be affected by a condition or assume, including compare operands and supported derived expressions.
- `collectPossibleValues()` enumerates a bounded set of immediate constants reachable through select/PHI trees.

**Dependencies and integration**

This code depends heavily on LLVM IR classes (`Value`, `Instruction`, `Operator`, `PHINode`, `SelectInst`, `CallBase`, `IntrinsicInst`), pattern-match helpers (`match`, `m_*`), numeric abstractions (`APInt`, `APFloat`, `ConstantRange`, `ConstantFPRange`, `KnownBits`), and analyses/configuration (`SimplifyQuery`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, `DataLayout`, `InstrInfoQuery`). It also consumes IR attributes and metadata such as `noundef`, `dereferenceable`, no-wrap flags, fast-math flags, and `!range`.

Its integration role is foundational analysis for optimization passes: it supplies reusable facts about values without transforming IR directly. InstCombine, vectorizers, loop optimizers, codegen preparation, and simplification logic can use these helpers to justify rewrites, speculation, min/max canonicalization, range tightening, alias/object reasoning, and UB/poison-preserving transformations.

**Risks and correctness sensitivities**

- Pointer-base reasoning is delicate around returned pointer aliases, capture behavior, PHIs in loops, and `ptrtoint` arithmetic. The visible comment stresses staying in sync with capture tracking to avoid noalias miscompiles.
- Undef/poison reasoning is high risk. The distinction between undef and poison affects branch conditions, shifts, vector operations, calls, intrinsics, no-wrap flags, metadata, and `freeze`.
- Floating min/max recognition must preserve NaN and signed-zero semantics. The code explicitly rejects patterns unless fast-math flags or known non-zero/non-NaN facts make them safe.
- Dominance reasoning is mixed: some paths use `DominatorTree`, while `getDomPredecessorCondition()` intentionally uses a cheap single-predecessor check. That limits precision but avoids heavier analysis.
- Many routines use recursion or scan limits (`MaxAnalysisRecursionDepth`, local instruction scan limit, visited caps). These protect compile time but create conservative failures.
- Vector handling is cautious, especially for scalable vectors and undef/poison elements in constants.

**Study notes**

Read this chunk as a collection of proof engines, not transformations. Most functions answer “can we prove X?” and must be sound under LLVM’s UB, poison, and attribute semantics. The recurring pattern is: try simple structural matches, refine with `KnownBits`/`ConstantRange`/metadata/assumptions, then bail out conservatively. For modifications, tests should cover poison/undef, vector lanes, signed-zero/NaN behavior, dominance context, no-wrap flags, and compile-time bounded recursion.
