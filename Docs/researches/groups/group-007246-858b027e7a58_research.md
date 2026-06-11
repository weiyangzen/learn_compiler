## `sources/llvm-project/llvm/unittests/IR/ConstantFPRangeTest.cpp`
- Purpose: regression and property-style tests for `llvm::ConstantFPRange`, especially interval semantics plus `QNaN`/`SNaN` membership, signed zeros, infinities, denormals, and cast/comparison/arithmetic behavior.
- Important symbols: `ConstantFPRangeTest` fixture prebuilds canonical ranges (`Full`, `Empty`, `Finite`, `NonNaN`, `Zero`, `NaN`, `Some`, etc.) over `APFloat::IEEEdouble()`. Helper generators such as `EnumerateConstantFPRanges*`, `EnumerateValuesInConstantFPRange`, and `AnyOfValueInConstantFPRange` drive exhaustive checks, mostly over `Float8E4M3` to keep search space tractable.
- Dependencies: `llvm/IR/ConstantFPRange.h`, `APFloat`, `FloatingPointMode`/`DenormalMode`, `FCmpInst`, `raw_string_ostream`, and `gtest`. The file also depends on LLVM’s floating-point classification flags like `fcFinite`, `fcNan`, `fcPosInf`.
- Integration role: validates the floating-range abstraction used by IR reasoning around constant folding, compare simplification, cast narrowing/widening, denormal flushing, and abstract interpretation of FP ops.
- Risks and study notes: many “exactness” checks are behind `EXPENSIVE_CHECKS`; NaN payloads are often intentionally ignored; exhaustive enumeration is on reduced FP8 semantics, so this is a proof-by-representative-model plus targeted double-precision edge cases. Good file to study the semantic split between `makeAllowedFCmpRegion`, `makeSatisfyingFCmpRegion`, and `makeExactFCmpRegion`.

## `sources/llvm-project/llvm/unittests/IR/ConstantRangeListTest.cpp`
- Purpose: tests `llvm::ConstantRangeList` as a canonicalized multi-interval container for integer ranges when a single `ConstantRange` is insufficient.
- Important symbols: `insert()` normalization/merging, `getConstantRangeList()` validation from `SmallVector<ConstantRange>`, `subtract()`, `unionWith()`, `intersectWith()`, and the local `GetCRL()` helper for concise construction from `(APInt, APInt)` pairs.
- Dependencies: `llvm/IR/ConstantRangeList.h`, `ConstantRange`, `APInt`, `SmallVector`, `ArrayRef`, and `gtest`.
- Integration role: protects the invariants that list elements are canonical, non-overlapping, and mergeable in a deterministic way; this matters anywhere LLVM needs more precision than one modular interval can represent.
- Risks and study notes: tests are example-driven rather than exhaustive; all cases use signed 64-bit `APInt`; invalid constructor cases show that wrapped/adjacent/overlapping ranges are rejected unless normalized through list operations. The subtraction tests are especially useful for understanding that removing a subrange can split one interval into two.

## `sources/llvm-project/llvm/unittests/IR/ConstantRangeTest.cpp`
- Purpose: the main verification harness for integer `llvm::ConstantRange`, covering set semantics, arithmetic/bitwise transfer functions, compare-region synthesis, nowrap reasoning, overflow classification, and conversions to/from `KnownBits`.
- Important symbols: fixture ranges `Full`, `Empty`, `One`, `Some`, `Wrap`; exhaustive helpers `EnumerateAPInts`, `EnumerateConstantRanges`, `TestRange`, `TestUnaryOpExhaustive`, and `TestBinaryOpExhaustive`; preference functions such as `PreferSmallestUnsigned` and `PreferSmallestSigned` encode what “optimal” approximation means for different APIs.
- Dependencies: `ConstantRange`, `APInt`, `BitVector`/`SmallBitVector`, `KnownBits`, `CmpPredicate`, `ICmpInst`, `Instruction`/`OverflowingBinaryOperator`, and `gtest`.
- Integration role: this is effectively a specification suite for LLVM’s modular integer range analysis. It validates both conservative correctness and, where promised, optimality of returned ranges under unsigned/signed/smallest preference policies.
- Risks: some operations are explicitly tested for correctness only, not optimality (`multiply`, some nowrap variants, broad shift cases); comments mark known conservative results and TODOs. UB/poison-sensitive ops are modeled by excluding invalid element pairs during exhaustive construction, so reading these tests requires tracking LLVM’s “no result for UB case” convention.
- Study notes: the key mental model is a half-open modular interval `[Lower, Upper)`, with separate notions of unsigned wrapping and signed wrapping. The exhaustive 1-bit and 4-bit sweeps make this the best file for learning how LLVM range reasoning is expected to behave.

## `sources/llvm-project/llvm/unittests/IR/ConstantsTest.cpp`
- Purpose: broad unit coverage for LLVM IR constants, constant expressions, constant folding, C API helpers, RAUW through constants, poison/undef behavior, vector splats, and some `DataLayout`-sensitive folding.
- Important symbols: `ConstantExpr::*` builders, `ConstantFoldBinaryInstruction`, `ConstantArray`/`ConstantVector` canonicalization to `ConstantData*`, `replaceAllUsesWith()` propagation through aggregates and GEPs, `LLVMAddAlias2`, `LLVMBlockAddress`, `LLVMConstFPFromBits`, and `toConstantRange()` on a byte-vector-like constant.
- Dependencies: core IR constant classes, `llvm-c/Core.h`, `AsmParser`, `Module`, `LLVMContext`, `Instruction`, `ConstantRange`, `DataLayout`-affected folding, and `gtest`.
- Integration role: verifies user-visible constant behavior across both C++ and C APIs, including folding of `i1` arithmetic, pointer/int cast folding, exact instruction reification from `ConstantExpr`, alias/block-address bindings, and poison-vs-undef distinctions in aggregates.
- Risks: several tests lock in current legacy/conservative behavior, such as function-pointer alignment assumptions when `DataLayout` is underspecified; the `CHECK` macro asserts exact printed instruction strings, so IR printer changes can break tests without semantic regressions.
- Study notes: this file is the best map for “what LLVM treats as a canonical constant form” and how constant objects self-rewrite after RAUW. The poison/undef vector tests are also a useful reference for elementwise equality semantics.

## `sources/llvm-project/llvm/unittests/IR/CoreBindings.cpp`
- Purpose: minimal smoke test for the C API version query.
- Important symbols: `LLVMGetVersion(&Major, &Minor, &Patch)` and the null-output-parameter case `LLVMGetVersion(nullptr, nullptr, nullptr)`.
- Dependencies: `llvm-c/Core.h`, `llvm/Config/llvm-config.h`, and `gtest`.
- Integration role: ensures the C binding exposes the build’s `LLVM_VERSION_*` values correctly and tolerates ignored outputs.
- Risks and study notes: coverage is intentionally tiny; it checks only one API and only value equality against compile-time macros. Good reference for the simplest possible C API unit-test pattern.

## `sources/llvm-project/llvm/unittests/IR/DataLayoutTest.cpp`
- Purpose: parser and query-behavior tests for `llvm::DataLayout`, including textual layout syntax, address-space metadata, pointer/null semantics, vector alignment rules, and cache invalidation.
- Important symbols: `DataLayout::parse()` returning `Expected<DataLayout>`, `EXPECT_THAT_EXPECTED(..., FailedWithMessage(...))`, parameterized `DataLayoutPrimitiveSpecificationTest`, and getters such as `getPointerSizeInBits`, `getIndexSize`, `getFunctionPtrAlign`, `getNonStandardAddressSpaces`, `mustNotIntroducePtrToInt`, `getNullPtrValue`, and `getDefaultGlobalsAddressSpace`.
- Dependencies: `DataLayout`, `Module`, `GlobalVariable`, `Type`, `LLVMContext`, `Triple`, LLVM testing support for `Expected`, and `gtest` parameterized tests.
- Integration role: this file is a contract test for the textual ABI/layout description that feeds IR legality, constant folding, pointer semantics, and backend-facing type layout decisions.
- Risks: parser diagnostics are tested by exact string, so wording changes are behavior changes here. There is also an apparent copy-paste mistake in the `peu/pue` non-integral-pointer block: two expectations compare `Custom.mustNotIntroduce*()` instead of `DL.mustNotIntroduce*()`, which weakens that specific assertion.
- Study notes: the file doubles as a compact grammar reference for layout strings. The newer pointer flags `e`, `u`, `z`, and `o` are especially important: they model external state, unstable representation, and non-zero null-pointer encodings.
