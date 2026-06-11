## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp`

This chunk implements many GlobalISel combine recognizers and builders for simplifying generic machine IR. The visible code is pattern-driven: match functions inspect `MachineInstr`/`Register` graphs using `mi_match`, `MachineRegisterInfo`, known-bits/value-tracking queries, and legality checks, then return a `BuildFnTy` lambda that rewrites the instruction with `MachineIRBuilder`.

Important symbols and transformations include:

- Floating-point select folding:
  - `getFPMinMaxOpcForSelect`, `computeRetValAgainstNaN`, `matchFPSelectToMinMax`, `matchSimplifySelectToMinMax`.
  - Converts `select (fcmp x, y), x, y` shapes into `G_FMINNUM`, `G_FMAXNUM`, `G_FMINIMUM`, or `G_FMAXIMUM`.
  - Carefully distinguishes ordered/unordered predicates, known-NaN behavior, signed-zero behavior, pointer destinations, compare one-use constraints, and target legality.

- Integer compare/select/minmax folding:
  - `matchSelectIMinMax` folds `(icmp X, Y) ? X : Y` into `G_UMIN`, `G_UMAX`, `G_SMIN`, or `G_SMAX`.
  - Requires non-pointer destination, non-equality predicate, one-use compare, matching select operands, and legality or pre-legalizer allowance.

- Select simplifications:
  - `tryFoldSelectOfConstants` rewrites scalar boolean selects over integer constants into `zext`, `sext`, `not`, `add`, `shl`, or `or`.
  - `tryFoldBoolSelectToLogic` rewrites boolean/vector-boolean selects into logical `and`/`or`, using `G_FREEZE` on selected operands where needed to preserve poison/undef behavior.
  - `matchSelect` dispatches these select-specific folds.

- Constant/vector helpers:
  - `isOneOrOneSplat`, `isZeroOrZeroSplat`, `isConstantSplatVector`, `getConstantOrConstantSplatVector`, `isConstantOrConstantVectorI`.
  - Support scalar constants and fixed-vector `G_BUILD_VECTOR` splats. Scalable vectors are explicitly unsupported in these helpers.

- Shift and arithmetic canonicalization:
  - `getMinUselessShift` and `matchShiftsTooBig` detect shifts that discard all meaningful bits and can fold to known results.
  - `matchCommuteConstantToRHS`, `matchCommuteFPConstantToRHS`, and `applyCommuteBinOpOperands` canonicalize constants to RHS, including special operand indices for overflow ops.
  - Several `matchFold...` functions combine add/sub chains with constants, e.g. `(A+C1)-C2 -> A+(C1-C2)`.

- Logical compare folding:
  - `tryFoldAndOrOrICmpsUsingRanges` combines `and`/`or` of two integer comparisons into one comparison using `ConstantRange`, optionally with masks and constant offsets.
  - `tryFoldLogicOfFCmps` combines `and`/`or` of two matching floating-point comparisons by merging predicate bitmasks.
  - `matchAnd` and `matchOr` dispatch these folds.

- Overflow operation folding:
  - `matchAddOverflow` handles `G_UADDO`/`G_SADDO`: dead carry elimination, constant RHS canonicalization, full constant folding, `x + 0`, reassociation with no-wrap adds, and known non-overflow/always-overflow cases using `ConstantRange`.
  - `matchSuboCarryOut` similarly folds signed/unsigned subtract-with-overflow based on known ranges.
  - These rely heavily on legality of `G_ADD`/`G_SUB` and legal constants for carry type.

- Floating-point power expansion:
  - `matchFPowIExpansion` consults target lowering profitability.
  - `applyExpandFPowI` expands integer exponent `powi` into repeated `G_FMUL`, with reciprocal handling for negative exponents and constant `1.0` for exponent zero.

- Vector/shuffle combines:
  - `matchUnmergeValuesAnyExtBuildVector` rewrites `G_UNMERGE_VALUES` of `G_ANYEXT` of `G_BUILD_VECTOR` into scalar any-extends followed by smaller build vectors.
  - `matchShuffleUndefRHS` turns RHS shuffle references into undef mask lanes.
  - `matchShuffleDisjointMask` replaces an unused shuffle source with `G_IMPLICIT_DEF`, commuting mask indices if only source 2 is used.
  - `commuteMask` updates shuffle indices between source halves.

- Miscellaneous:
  - `matchRedundantBinOpInEquality` simplifies comparisons like `(X + Y) == X` or `(X ^ Y) != X` into comparisons against zero.
  - `matchSimplifyNegMinMax` changes negated min/max forms into inverse min/max opcodes.
  - `matchCtls` recognizes idioms around `ctlz`, sign masks, and optional bit forcing to build `G_CTLS`.
  - `matchAVG` validates legality and operand type compatibility for average idioms.

Key dependencies visible in this chunk include `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `TargetOpcode`, `GSelect`, `GICmp`, `GFCmp`, `GAdd`, `GSub`, `GShuffleVector`, `ConstantRange`, `APInt`, `KnownBits`, `CmpInst`, `ICmpInst`, `FCmpInst`, target legality interfaces such as `isLegal`, `isLegalOrBeforeLegalizer`, `isConstantLegalOrBeforeLegalizer`, and value-tracking through `VT`.

The integration role is as a reusable combine helper layer for GlobalISel. Each matcher recognizes a local machine-IR idiom, validates semantic safety and target legality, and records a builder lambda. Application helpers then build replacement generic instructions and erase or replace the old instruction. The code is sensitive to legalization phase behavior: many folds are guarded by “legal or before legalizer” checks so they can run both before and after target legalization constraints are fully enforced.

Main risks are semantic edge cases: NaN handling, signed zero, poison/undef propagation, one-use assumptions, vector lane semantics, scalable-vector exclusions, pointer types, overflow flags, and legality mismatches between old and replacement opcodes. The FP min/max select fold is especially subtle because `fminnum/fmaxnum` and `fminimum/fmaximum` differ around NaNs and signed zero. Range-based compare folding is also high-risk because it synthesizes masks, offsets, constants, and predicates from `ConstantRange` reasoning.

Study notes: read these functions as small proof obligations. For each combine, identify the matched IR shape, the semantic preconditions, legality checks, and the exact replacement emitted by `MatchInfo`. Pay particular attention to uses of `MRI.hasOneNonDBGUse`, `m_OneUse`, and `m_OneNonDBGUse`; they often justify deleting or folding producer instructions. Also track when constants are obtained “with look-through,” since COPYs and fold barriers affect canonicalization behavior.
