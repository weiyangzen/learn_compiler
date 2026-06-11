## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp`

**Purpose:** Implements a large portion of LLVM InstCombine’s integer comparison folding logic, especially `icmp` canonicalization and strength reduction. This chunk covers helper routines and many `InstCombinerImpl::foldICmp*` paths for constants, casts, arithmetic, bitwise ops, shifts, GEP/pointer comparisons, min/max, overflow idioms, and intrinsic comparisons.

**Important symbols/configuration:**
- `DEBUG_TYPE "instcombine"` and `STATISTIC(NumSel, ...)` provide pass diagnostics/statistics.
- `ProfcheckDisableMetadataFixes` gates whether transformed `select` instructions inherit metadata.
- Arithmetic helpers: `addWithOverflow()`, `subWithOverflow()`, `computeOverflow()`, `OptimizeOverflowCheck()`.
- Pointer/GEP folds: `foldCmpLoadFromIndexedGlobal()`, `foldGEPICmp()`, `transformToIndexedCompare()`, `canRewriteGEPAsOffset()`, `rewriteGEPAsOffset()`.
- Constant/binary folds: `foldICmpWithZero()`, `foldICmpWithConstant()`, `foldICmpBinOpWithConstant()`, and opcode-specific helpers for `add`, `sub`, `mul`, shifts, `and`, `or`, `xor`, `div`, `rem`.
- Cast folds: `foldICmpWithTrunc()`, `foldICmpWithZextOrSext()`, `foldICmpWithCastOp()`, `foldICmpBitCast()`.
- Intrinsic folds: handles `ctpop`, `ctlz`, `cttz`, `abs`, `bswap`, `bitreverse`, `fshl/fshr`, saturating arithmetic, `scmp/ucmp`, and overflow intrinsics.
- Pattern utilities include `isSignTest()`, `isMaskOrZero()`, `createLogicFromTable()`, `collectOffsetOp()`, and several local fold helpers.

**Dependencies:** This file relies heavily on LLVM IR and analysis APIs: `PatternMatch`, `APInt/APFloat`, `ConstantRange`, `KnownBits`, `DataLayout`, `InstructionSimplify`, `ConstantFolding`, `CmpInstAnalysis`, `CaptureTracking`, `VectorUtils`, intrinsic classes, and InstCombine’s internal builder/worklist/replacement utilities. Many transforms depend on target/layout information through `DL`, `TLI`, `SQ`, dominance conditions, and known bits/ranges.

**Integration role:** These routines are called by InstCombine’s comparison visitors, primarily to replace expensive or less canonical `icmp` forms with simpler predicates, constants, bit tests, range tests, intrinsic overflow checks, or comparisons on original operands. The code integrates with InstCombine’s mutation model via `replaceInstUsesWith()`, `eraseInstFromFunction()`, `addToWorklist()`, and `Builder` insertion points.

**Risks and correctness constraints:**
- Many folds depend on poison/undef, nowrap flags, `exact`, `inbounds`, one-use checks, signedness, vector element widths, address spaces, and scalable type exclusions.
- Pointer comparison folding is especially constrained: signed GEP compares are avoided, address-space casts and vector pointers are limited, and inbounds/null reasoning is carefully separated.
- Several transforms deliberately avoid increasing instruction count or register pressure using `hasOneUse()` and PHI-use checks.
- Constant-range rewrites must preserve signed/unsigned semantics and overflow behavior.
- Some comments flag TODO/FIXME areas: vector pointer support, non-splat vectors, refactoring duplicated simplify logic, and expanding overflow/saturating idiom handling.

**Study notes:**
- This chunk is a dense catalog of InstCombine idioms. A useful reading path is: zero/constant folds, binop-specific folds, cast folds, pointer/GEP folds, then intrinsic/overflow folds.
- The recurring pattern is: match a recognizable IR shape, prove semantic equivalence using flags/analysis, then emit a more canonical form.
- Pay close attention to when folds use `Cmp.isEquality()` versus relational predicates; many arithmetic identities are only valid for equality or only under `nuw/nsw/exact`.
- The file frequently prefers forms that expose later simplifications, such as replacing comparisons of masked/shifted values with range checks or comparisons against zero.
- The provided chunk ends mid-`processUMulZExtIdiom()`, so multiplication overflow idiom handling is only partially visible here.
