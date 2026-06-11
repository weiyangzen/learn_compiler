## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

This chunk exposes Clang AST constant-evaluation entry points and several helper paths for integral constant expressions, object/string size folding, initializer/destructor evaluation, and lifetime builtins. It is the public-facing tail of the constant evaluator: `Expr::*` APIs create `EvalInfo`, select an `EvaluationMode`, optionally delegate to the newer constexpr interpreter, then validate results with constant-expression checks.

Important symbols and flows:

- `Expr::EvaluateAsRValue`, `EvaluateAsBooleanCondition`, `EvaluateAsInt`, `EvaluateAsFixedPoint`, `EvaluateAsFloat`, `EvaluateAsLValue` are API wrappers around lower-level evaluator routines such as `::EvaluateAsRValue`, `::EvaluateAsInt`, `EvaluateLValue`, and `HandleConversionToBool`.
- `Expr::EvaluateAsConstantExpr` evaluates full constant expressions, including temporary materialization via `MaterializeTemporaryExpr`, full-expression cleanup through `FullExpressionRAII`, memory leak checking, and class-template-argument constant destruction.
- `Expr::EvaluateAsInitializer` evaluates variable initializers, using `VarDecl`, lifetime extension, full-expression cleanup, `CheckConstantExpression`, and `CheckMemoryLeaks`.
- `VarDecl::evaluateDestruction` validates constant destruction by copying the evaluated value or synthesizing default initialization.
- `CheckICE`, `CheckEvalInICE`, `ICEKind`, and `ICEDiag` implement pre-C++11 / C ICE classification rules, with detailed per-`StmtClass` handling.
- `EvaluateCPlusPlus11IntegralConstantExpr`, `isIntegerConstantExpr`, `getIntegerConstantExpr`, `isCXX98IntegralConstantExpr`, and `isCXX11ConstantExpr` bridge language-mode-specific integer/core constant-expression checks.
- `EvaluateWithSubstitution` builds a fake constexpr call context for evaluating expressions with substituted arguments and optional `this`.
- `isPotentialConstantExpr` and `isPotentialConstantExprUnevaluated` test whether functions or expressions could be constant-evaluable, fabricating call frames or object state where needed.
- `tryEvaluateObjectSize`, `tryEvaluateString`, `EvaluateCharRangeAsString`, and `tryEvaluateStrLen` implement constant folding helpers for object size and string/character ranges.
- `EvaluateBuiltinIsWithinLifetime` implements semantic checking for `__builtin_is_within_lifetime` / `std::is_within_lifetime` in constant contexts.

Key configuration/dependency points:

- Evaluation behavior depends heavily on `EvalInfo` flags: `InConstantContext`, `CheckingForUndefinedBehavior`, `CheckingPotentialConstantExpression`, and `EnableNewConstInterp`.
- The new constexpr interpreter is integrated through `Ctx.getInterpContext()` with methods such as `evaluate`, `evaluateAsInitializer`, `isPotentialConstantExpr`, `evaluateString`, `evaluateCharRange`, and `evaluateStrlen`.
- Language mode gates matter: `CPlusPlus`, `CPlusPlus11`, `C23`, and `C99` change initializer handling, integer constant expression rules, member access acceptance, and comma-expression behavior.
- AST dependencies include `Expr`, `VarDecl`, `FunctionDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CallExpr`, `CastExpr`, `BinaryOperator`, `UnaryOperator`, `InitListExpr`, `StringLiteral`, and many `StmtClass` variants.
- LLVM support types used visibly include `APValue`, `APSInt`, `APFloat`, `SmallVector`, `ArrayRef`, `StringRef`, `TimeTraceScope`, and `std::optional`.

Integration role:

- This code is the semantic boundary between AST clients and Clang’s constant evaluator. Sema and other AST users can ask whether an expression is foldable, a valid constant expression, an integer constant expression, a string, an object size, or has constant destruction.
- It also mediates between legacy evaluator implementation and the newer interpreter. Most public APIs check `Info.EnableNewConstInterp` and route to interpreter methods where supported.
- Cleanup/lifetime handling is central: full-expression scopes, temporary destruction, lifetime extension, parameter cleanup discarding, and memory-leak checks are part of observable correctness for C++ constant evaluation.

Risks and sharp edges:

- Side-effect policy is subtle. Many APIs evaluate with `IgnoreSideEffects` but later reject results through `hasUnacceptableSideEffect`, `Result.HasSideEffects`, or `Status.HasSideEffects`.
- Full-expression cleanup is mandatory in several paths; missed `FullExpressionRAII`, `Scope.destroy()`, or `discardCleanups()` handling can create incorrect constexpr behavior.
- ICE classification is rule-heavy and language-version-sensitive. Small changes in `CheckICE` can affect diagnostics and compatibility for C, C99, C23, C++98, and GNU extensions.
- Division/remainder ICE checks avoid evaluating undefined operations such as divide by zero or signed min divided by `-1`; this is an intentional guard against evaluator diagnostics during classification.
- String and char-range evaluation has bounds concerns noted by FIXME: `EvaluateCharRangeAsStringImpl` converts size with `getZExtValue()` and only lightly guards excessive sizes.
- `EvaluateBuiltinIsWithinLifetime` has precise diagnostic-location behavior depending on whether the call originates from `std::is_within_lifetime`; changing it can affect user-facing diagnostics.

Study notes:

- Track each public `Expr::*` API by three questions: which `EvaluationMode` it uses, whether it sets `InConstantContext`, and whether it validates with `CheckConstantExpression` or only folds.
- Compare legacy and new-interpreter branches side by side; the public contract must remain equivalent even though implementation paths differ.
- `CheckICE` is best read as a decision table over `StmtClass`; many rejected nodes are rejected categorically before special cases for casts, calls, operators, conditionals, and references.
- Pay special attention to comments citing C++23 temporary destruction and C99 ICE rules; they explain why evaluation is not just value computation but also lifetime and rule conformance.
