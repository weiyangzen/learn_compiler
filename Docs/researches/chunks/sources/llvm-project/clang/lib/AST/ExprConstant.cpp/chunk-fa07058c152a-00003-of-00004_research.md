## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp` Chunk Notes

**Purpose:** This chunk implements large parts of Clang AST constant expression evaluation for vectors, matrices, arrays, integers, fixed-point, floating-point, complex values, atomics, and void expressions. It folds many language constructs and target builtins into `APValue`, `APSInt`, `APFloat`, `APFixedPoint`, `LValue`, and `ComplexValue` representations.

**Important symbols and behavior:**
- `VectorExprEvaluator` handles target/vector builtins, including many X86 intrinsics: PCLMULQDQ, GFNI affine/mul, vector inserts/extracts, byte shifts, align/permute/shuffle operations, mask compares, min/max FP intrinsics, and float-to-half conversion.
- `VisitConvertVectorExpr`, `VisitShuffleVectorExpr`, and `handleVectorShuffle` evaluate vector conversions and `__builtin_shufflevector`; `-1` shuffle masks are rejected in constexpr because top-level indeterminate `APValue` is not allowed.
- `MatrixExprEvaluator` evaluates constant matrix casts and initializer lists, including HLSL aggregate splat and elementwise casts.
- `ArrayExprEvaluator` evaluates array initialization, string literal initialization, array fillers, `EmbedExpr`, `ArrayInitLoopExpr`, array construction, and HLSL aggregate/elementwise casts.
- `IntExprEvaluator` is central for integer constant evaluation. It supports literals, enum constants, traits, `sizeof`/`alignof`, pointer-to-integer GNU extensions, builtin folding, binary/unary operators, casts, pointer comparison/subtraction, and diagnostics for invalid constexpr behavior.
- `FixedPointExprEvaluator` implements fixed-point literals, casts, unary ops, arithmetic, shifts, division-by-zero checks, and overflow handling.
- `FloatExprEvaluator` evaluates floating literals, arithmetic, casts, and FP builtins such as `inf`, `nan`, `fabs`, `copysign`, `fmin/fmax`, `fmaximum_num/fminimum_num`, FMA, and an X86 vector float extract.
- `ComplexExprEvaluator` evaluates complex literals, casts, arithmetic, `_Complex` init lists, and `__builtin_complex`.
- `AtomicExprEvaluator` mainly handles `CK_NonAtomicToAtomic` and zero initialization for atomic-wrapped values.
- `VoidExprEvaluator` handles `void` constant evaluation, `__builtin_assume`, operator delete, and constexpr `delete`.
- `Evaluate`, `EvaluateInPlace`, `EvaluateAsRValue`, and `FastEvaluateAsRValue` are dispatch/entry helpers that select the appropriate evaluator by expression type.

**Notable builtin/configuration coverage:**
- X86 SIMD/vector folding includes carry-less multiply, GFNI, AVX lane shuffles/inserts, byte alignment, permutes, vector mask logic, CRC32C, BMI bit extraction/deposit/extract, AVX-512 mask tests, and vector compare masks.
- Generic builtins include object size, dynamic object size, constant-p, classify-type, bit reverse, byte swap, clz/ctz/popcount/parity, rotate, C23 `stdc_*` bit builtins, overflow arithmetic, reduce operations, string/memory comparisons, strlen/wcslen, atomic lock-free checks, and alignment helpers.
- Floating-point behavior depends on `FPOptions`, constrained FP mode, target NaN encoding, and active rounding mode.
- Object-size evaluation uses `LValue` designators, object layout, flexible array member rules, alloc-size metadata, and conservative fallbacks.

**Dependencies visible in this chunk:**
- LLVM ADTs and numerics: `APValue`, `APInt`, `APSInt`, `APFloat`, `APFixedPoint`, `SmallVector`, `ArrayRef`, `std::optional`.
- Clang AST and semantic structures: `Expr`, `CallExpr`, `CastExpr`, `BinaryOperator`, `UnaryOperator`, `VectorType`, `ConstantMatrixType`, `ConstantArrayType`, `RecordDecl`, `FieldDecl`, `ASTRecordLayout`, `QualType`, `ASTContext`.
- Evaluation infrastructure: `EvalInfo`, `LValue`, `SubobjectDesignator`, `SpeculativeEvaluationRAII`, `FullExpressionRAII`, diagnostics via `FFDiag`, `CCEDiag`, `Error`, and `Success`.
- Target and ABI-sensitive information from `ASTContext`/`TargetInfo`: type sizes, alignment, atomic inline width, EH data register numbers, NaN encoding, pointer width, record layout.

**Integration role:**
- This code is part of Clang’s interpreter/constant folder for AST expressions. It bridges parsed/semantic AST nodes to constant `APValue` results used by constexpr checking, folding, diagnostics, builtin folding, and likely later IR/codegen decisions.
- The evaluator is highly type-directed: top-level `Evaluate` dispatches by expression type, while specialized evaluators recursively call common helpers such as `EvaluateInteger`, `EvaluateFloat`, `EvaluateVector`, `EvaluatePointer`, `EvaluateArray`, and `EvaluateRecord`.
- Target-specific builtin folding is embedded directly in expression evaluation, making this file a compatibility layer between source-level intrinsics and their compile-time semantics.

**Risks and sharp edges:**
- Many X86 intrinsic cases manually decode immediates, lane sizes, masks, and element widths; off-by-one or wrong lane interpretation would silently misfold constexpr intrinsic results.
- Several cases assume vector lengths, element widths, or power-of-two masks via `assert`; invalid ASTs may crash in assertions rather than produce recoverable diagnostics.
- Pointer comparison/subtraction logic is deliberately conservative but complex; it depends on designator validity, object bases, flexible array rules, weak symbols, string literal overlap, zero-sized objects, and one-past-end handling.
- `__builtin_object_size` behavior is compatibility-sensitive and has multiple fallback modes depending on `Type`, side effects, allocation metadata, invalid bases, and flexible array members.
- Floating and complex arithmetic must preserve language and target semantics around NaNs, infinities, signaling NaNs, constrained FP, rounding modes, and Annex G complex rules.
- Some behavior is explicitly GNU/MS/X86 extension folding, so changes can affect compatibility with GCC/MSVC expectations.
- `DataRecursiveIntBinOpEvaluator` avoids stack overflow for deep binary expressions; modifying integer binary evaluation without respecting this path could reintroduce recursion risks.
- Array initialization mutates internal `APValue` representation based on initialized element count and filler semantics; incorrect resizing/copying can corrupt later initializer references.

**Study notes:**
- Start with the dispatch flow: `EvaluateAsRValue` → `Evaluate` → type-specific evaluator.
- For integer work, study `IntExprEvaluator::VisitBuiltinCallExpr`, `VisitBinaryOperator`, and `DataRecursiveIntBinOpEvaluator`.
- For aggregate initialization, study `ArrayExprEvaluator::VisitCXXParenListOrInitListExpr` and `VisitCXXConstructExpr`.
- For target intrinsic folding, inspect each switch case against the hardware intrinsic semantics; this chunk contains many hand-written bit/lane transformations.
- Diagnostics are part of semantics here: many failures intentionally emit constexpr notes instead of merely returning `false`.
- HLSL support appears integrated across scalar, vector, matrix, and array evaluators through aggregate splat, elementwise cast, vector/matrix truncation, and array rvalue handling.
