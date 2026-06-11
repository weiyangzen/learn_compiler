## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineShifts.cpp`
Purpose: shift-focused InstCombine logic for `shl`, `lshr`, and `ashr`. This file is the shift canonicalization and legality layer: it rewrites nested shifts, pushes shifts through other ops, removes redundant masks, infers flags, and recognizes “shifted sign/zero-bit extraction” idioms.

Important symbols/configuration:
- `canTryToConstantAddTwoShiftAmounts()` guards reassociation when shift amounts may have been looked through `zext`; it prevents bogus “sum < bitwidth” reasoning after narrowing.
- `reassociateShiftAmtsOfTwoSameDirectionShifts()` folds `(x << Q) << K`, `(x >> Q) >> K`, and selected trunc/right-shift patterns; also has an analysis-only path for sign-bit extraction.
- `dropRedundantMaskingOfLeftShiftInput()` removes or rebuilds masks before `shl` when the post-shift live bits make the original mask redundant.
- `foldShiftOfShiftedBinOp()`, `commonShiftTransforms()`, `FoldShiftByConstant()` are the main generic shift-combine entry points.
- `canEvaluateShifted()`, `canEvaluateShiftedShift()`, `getShiftedValue()`, `foldShiftedShift()` propagate constant shifts into expressions to shorten dependency chains.
- `foldLShrOverflowBit()` recognizes `lshr` of widened adds and rewrites to overflow tests.
- `setShiftFlags()` infers `nuw`/`nsw`/`exact` from `KnownBits`.
- Visitors `visitShl()`, `visitLShr()`, `visitAShr()` layer opcode-specific combines on top of the shared helpers.
- `foldVariableSignZeroExtensionOfVariableHighBitExtract()` recognizes variable-width sign/zero extension around extracted high bits.

Dependencies:
- Heavy use of `PatternMatch` matchers, `SimplifyQuery`, `simplifyAddInst`/`simplifySubInst`, `ConstantFold*`, `computeKnownBits`, `ComputeNumSignBits`, `MaskedValueIsZero`, `CmpIntrinsic`, and IR builders.
- Depends on InstCombine infrastructure for one-use checks, worklist behavior, replacement helpers, and flag propagation.
- Uses LLVM intrinsics opportunistically (`ctlz`, `cttz`, `ctpop`, `bswap`) to collapse shifts into compares or narrower ops.

Integration role:
- This is the shift-specific implementation behind InstCombine’s `visitShl/LShr/AShr`.
- It also consumes demanded-bits reasoning via `SimplifyDemandedInstructionBits()` and feeds later combines by producing more canonical masks, compares, and narrowed operations.
- Many transforms are explicitly profitability-aware: they require one-use, avoid breaking canonical `not` forms, and preserve flags only when provably safe.

Risks:
- Correctness is tightly coupled to poison/UB rules for shifts: almost every fold checks shift amounts against bitwidth or drops flags when that proof is weakened.
- Truncation between shifts is a recurring hazard; the code handles it conservatively and often requires one-use to avoid introducing extra live instructions.
- Several transforms are exact-flag / wrap-flag sensitive; losing or over-preserving `exact`, `nuw`, or `nsw` would change semantics.
- `undef` handling is nontrivial in mask rebuilding; this file deliberately replaces some `undef` shift counts with sentinel constants to preserve undefinedness through re-created shifts.

Study notes:
- Read `commonShiftTransforms()` first; it is the dispatch hub.
- Then study `visitShl`, `visitLShr`, `visitAShr` as opcode-specific rule catalogs.
- The most legality-sensitive helpers are `reassociateShiftAmtsOfTwoSameDirectionShifts()`, `dropRedundantMaskingOfLeftShiftInput()`, and `canEvaluateShifted()`.

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineSimplifyDemanded.cpp`
Purpose: general “only the demanded part matters” simplification engine for InstCombine. It simplifies integer instructions by demanded bits, vectors by demanded lanes, and floating-point ops by demanded FP classes, while also computing `KnownBits` / `KnownFPClass`.

Important symbols/configuration:
- `VerifyKnownBits` is a hidden debug option that cross-checks `SimplifyDemandedBits()` against `computeKnownBits()`.
- `SimplifyDemandedVectorEltsDepthLimit` bounds recursive vector-lane simplification.
- `ShrinkDemandedConstant()` is the basic “mask away unused constant bits” primitive.
- `SimplifyDemandedInstructionBits()` / `SimplifyDemandedBits()` / `SimplifyDemandedUseBits()` are the integer demanded-bits entry points.
- `SimplifyMultipleUseDemandedBits()` provides context-only simplification when the producer has multiple users.
- `simplifyShrShlDemandedBits()` and `simplifyShiftSelectingPackedElement()` are notable shift-aware demanded-bit helpers.
- `SimplifyDemandedVectorElts()` is the vector-lane counterpart, tracking poison lanes and simplifying shuffles/inserts/selects/bitcasts/masked loads.
- FP-class logic is handled by `SimplifyDemandedInstructionFPClass()`, `SimplifyDemandedUseFPClass()`, `SimplifyMultipleUseDemandedFPClass()`, plus many helpers such as `getFPClassConstant()`, `inferFastMathValueFlags()`, and `simplifyDemandedFPClass*` routines.

Dependencies:
- Uses `KnownBits`, `KnownFPClass`, `ValueTracking`, `PatternMatch`, `IntrinsicInst`, `ProfDataUtils`, `DataLayout`, `FastMathFlags`, `DenormalMode`, and InstCombine’s builder/replacement utilities.
- Relies on target hooks like `targetSimplifyDemandedUseBitsIntrinsic()` and vector/FPClass intrinsic hooks for target-specific behavior.
- Ties into debug-info salvage and poison/attribute dropping when rewrites weaken original guarantees.

Integration role:
- This file is shared infrastructure used throughout InstCombine; the shift combiner in the other file calls into it early (`SimplifyDemandedInstructionBits`) and later benefits from the known-bits facts it computes.
- It is both an analysis and rewrite layer: sometimes it mutates an instruction in place, sometimes replaces a use with a context-specific value, and sometimes only computes known information for downstream combines.
- The split between single-use and multiple-use paths is central to its design.

Risks:
- Many rewrites must drop flags/metadata after simplification: `nuw`/`nsw`, `exact`, disjointness, fast-math flags, and UB-implying attrs are all actively managed.
- Pointer results are treated specially because provenance prevents naive constant replacement; `ptrmask` handling is deliberately conservative.
- Vector poison vs. undef semantics are subtle here; comments explicitly call out places where poison propagation is approximate or intentionally conservative.
- Depth limits and one-use checks are part of the correctness/performance model; removing them would risk compile-time blowups or non-profitable duplication.

Study notes:
- For integer reasoning, start at `SimplifyDemandedUseBits()`; it is the main opcode switch.
- For vector behavior, `SimplifyDemandedVectorElts()` shows how lane demand and poison tracking interact.
- For FP, the key pattern is: adjust demanded mask from FMF, recursively simplify operands, compute `KnownFPClass`, then possibly fold to constants or infer stronger FMF.
