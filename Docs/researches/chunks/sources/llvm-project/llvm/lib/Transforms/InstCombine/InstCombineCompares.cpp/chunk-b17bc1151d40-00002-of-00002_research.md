## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp`

This chunk implements a large part of LLVM InstCombine’s compare folding logic for `icmp` and `fcmp`. Its purpose is to canonicalize comparisons, replace redundant compare idioms with simpler IR, and expose forms that later LLVM analyses/codegen understand better.

Important symbols and helpers visible here include:

- `processUMulZExtIdiom(...)`: recognizes widened `zext` multiply overflow checks and replaces them with `llvm.umul.with.overflow`.
- `getDemandedBitsLHSMask(...)`: computes which LHS bits matter for constant integer comparisons.
- `InstCombinerImpl::dominatesAllUses(...)` and `replacedSelectWithOperand(...)`: support select/cmp/branch rewrites guarded by dominance.
- `foldICmpUsingKnownBits(...)`: uses `KnownBits`, demanded bits, and range reasoning to fold or rewrite integer comparisons.
- `foldICmpUsingBoolRange(...)`, `canonicalizeICmpBool(...)`: simplify comparisons involving boolean-like values.
- `canonicalizeCmpWithConstant(...)`, `canonicalizeICmpPredicate(...)`: normalize predicates and constants.
- `foldVectorCmp(...)`: moves vector reverse/shuffle operations after comparisons when profitable.
- `foldICmpCommutative(...)`: handles commuted integer compare folds for GEPs, selects, min/max, abs, shifts, divisions, and masked values.
- `InstCombinerImpl::visitICmpInst(...)`: main integer-compare visitor coordinating the fold order.
- `foldFCmpIntToFPConst(...)`: rewrites FP comparisons of integer-to-FP conversions into integer comparisons when precision and range allow.
- `foldCmpSelectOfConstants(...)`: reduces compares of constant-valued selects into boolean logic tables.
- `foldFCmpReciprocalAndZero(...)`, `foldFCmpFpTrunc(...)`, `foldFabsWithFcmpZero(...)`, `foldSqrtWithFcmpZero(...)`, `foldFCmpFSubIntoFCmp(...)`: targeted floating-point compare simplifications.
- `InstCombinerImpl::visitFCmpInst(...)`: main floating-point compare visitor.

Dependencies are LLVM IR and analysis primitives: `ICmpInst`, `FCmpInst`, `CmpInst`, `Instruction`, `Value`, `Constant`, `APInt`, `APFloat`, `KnownBits`, `SimplifyQuery`, `DataLayout`, `DominatorTree`, `Intrinsic`, `IRBuilder`, `PatternMatch`, `SelectPatternResult`, and InstCombine helpers such as `replaceInstUsesWith`, `replaceOperand`, `foldOpIntoPhi`, `simplifyICmpInst`, and `simplifyFCmpInst`.

Integration role: this code is central to the InstCombine pass. `visitICmpInst()` and `visitFCmpInst()` are dispatch points invoked while simplifying LLVM IR compare instructions. The chunk shows careful sequencing: cheap canonicalization and InstSimplify happen early; min/max idioms are protected from destructive rewrites; more specialized folds happen later. Several transforms intentionally preserve or adjust flags such as `nuw`, `nsw`, `nnan`, `ninf`, and `samesign`.

Risks and correctness constraints are significant:

- Many folds depend on poison, undef, wrapping flags, exact FP semantics, denormal mode, NaN/infinity behavior, and dominance.
- Some transforms are deliberately blocked for vectors, non-legal integer widths, multi-use values, or non-one-use patterns.
- FP folds must preserve ordered/unordered predicate behavior around NaNs.
- Integer-to-FP folds are only valid when precision loss cannot affect the comparison.
- Select/min/max preservation avoids infinite combine loops and keeps idioms visible to ScalarEvolution and codegen.
- Replacing multiply overflow checks must preserve other uses of the original multiply via trunc/and rewrites.

Study notes: this file is a dense catalogue of LLVM compare canonicalization patterns. The safest way to study it is by following `visitICmpInst()` and `visitFCmpInst()` top-down, because fold ordering is part of correctness. Pay special attention to comments mentioning infinite loops, dominance, one-use checks, legal integer widths, and fast-math flags; those are usually the reason a seemingly obvious algebraic transform is conditional.
