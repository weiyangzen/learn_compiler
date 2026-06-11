## `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp`

Partial chunk of Clang semantic checking implementation. This section covers diagnostics and semantic validation around implicit conversions, expression completion, sequencing, array bounds, Objective-C ARC assignment safety, layout/type-tag compatibility, packed-member alignment, vector/matrix builtins, and TCB enforcement.

**Purpose**

This code implements many `Sema` checks that run after or during expression construction:

- implicit conversion diagnostics, including integer/sign/float conversions, bool-like conversions, atomic implicit sequence consistency warnings, and conditional/comma handling
- completed-expression checks: implicit conversions, unsequenced operations, and integer overflow
- warnings for always-non-null pointer expressions, empty statement bodies, self-move, cast alignment, array bounds, unsafe Objective-C assignments, packed member address-taking, and TCB violations
- validation/type-setting for selected builtin calls, especially vector math and matrix load/store builtins
- helper logic for layout compatibility and `argument_with_type_tag` / `type_tag_for_datatype`

**Important Symbols**

- `AnalyzeImplicitConversionsWorkItem`: work-list item for non-recursive expression traversal.
- `AnalyzeImplicitConversions(...)`: central data-recursive walker for implicit conversion diagnostics.
- `CheckBoolLikeConversion`: C-only bool-like conversion warning helper.
- `Sema::CheckImplicitConversions`, `Sema::CheckCompletedExpr`: public integration points for expression-level checking.
- `SequenceChecker`: visitor that detects unsequenced modifications/uses of the same object.
- `SequenceTree`: internal region model used by `SequenceChecker` to represent sequencing relationships.
- `Sema::DiagnoseAlwaysNonNullPointer`: warns on `this`, functions, arrays, references, `nonnull`, and `returns_nonnull` values used as nullable/bool pointers.
- `Sema::CheckForIntOverflow`: evaluates expression subtrees for overflow.
- `Sema::CheckParmsForFunctionDef`: validates function definition parameters.
- `getBaseAlignmentAndOffsetFromLValue`, `getBaseAlignmentAndOffsetFromPtr`: infer alignment and constant offsets for cast-alignment diagnostics.
- `Sema::CheckCastAlign`: emits `-Wcast-align`.
- `Sema::CheckArrayAccess`: diagnoses compile-time-detectable out-of-bounds array/pointer arithmetic.
- `Sema::checkUnsafeAssigns`, `Sema::checkUnsafeExprAssigns`: Objective-C ARC weak/assign lifetime diagnostics.
- `Sema::DiagnoseEmptyStmtBody`, `Sema::DiagnoseEmptyLoopBody`: `-Wempty-body` checks.
- `Sema::DiagnoseSelfMove`: detects `x = std::move(x)` and equivalent static-cast/member cases.
- `isLayoutCompatible`, `Sema::IsLayoutCompatible`: C++ layout compatibility helpers.
- `Sema::IsPointerInterconvertibleBaseOf`: standard-layout pointer interconvertibility check.
- `FindTypeTagExpr`, `GetMatchingCType`, `Sema::CheckArgumentWithTypeTag`: type-tag validation path.
- `Sema::RefersToMemberWithReducedAlignment`, `CheckAddressOfPackedMember`: packed member alignment diagnostics.
- `Sema::BuiltinVectorMath`, `BuiltinElementwiseMath`, `BuiltinElementwiseTernaryMath`: vector/math builtin semantic checks.
- `Sema::BuiltinMatrixTranspose`, `BuiltinMatrixColumnMajorLoad`, `BuiltinMatrixColumnMajorStore`: matrix builtin validation and result typing.
- `Sema::CheckTCBEnforcement`: warns when code marked with `enforce_tcb` calls outside its trusted computing base.

**Dependencies And Configuration**

This code depends heavily on Clang AST/Sema infrastructure:

- AST nodes: `Expr`, `BinaryOperator`, `UnaryOperator`, `CallExpr`, `CastExpr`, `InitListExpr`, `MemberExpr`, `DeclRefExpr`, `CXXOperatorCallExpr`, `CXXConstructExpr`, `ArraySubscriptExpr`, `ObjCPropertyRefExpr`, etc.
- semantic services: `Sema::Diag`, `DiagRuntimeBehavior`, `RequireCompleteType`, `RequireNonAbstractType`, `MarkFunctionReferenced`, `DiagnoseUseOfDecl`, `tryConvertExprToType`
- context/configuration: `ASTContext`, `LangOptions`, `SourceManager`, `TargetInfo`, diagnostics enablement
- LLVM utilities: `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `APSInt`, `APInt`, `StringSet`, `ArrayRef`, `SaveAndRestore`

Important language/config branches visible here:

- C vs C++ affects bool-like conversion diagnostics and sequencing rules.
- C++11/C++17/C++20 enable different sequencing rules for assignment, calls, overloaded operators, list initialization, and parenthesized list initialization.
- HLSL disables the C++ list-initialization narrowing suppression path for implicit conversions.
- Objective-C ARC lifetime checks depend on `ObjCLifetime`.
- matrix builtins require `LangOpts.MatrixTypes` and column-major layout.
- `StrictFlexArraysLevel` affects flexible-array-like bounds checking.
- diagnostics often short-circuit when ignored, in unevaluated context, in template instantiation, in macros, or for dependent expressions.

**Integration Role**

`Sema::CheckCompletedExpr` ties together several checks for a completed expression:

1. sets constant-evaluation override state
2. runs `CheckImplicitConversions`
3. runs `CheckUnsequencedOperations` when not instantiation-dependent
4. runs `CheckForIntOverflow` when not constexpr and not value-dependent

The chunk is therefore part of Clang’s semantic diagnostics layer rather than parsing or code generation. It consumes already-built AST expressions and updates diagnostics, expression argument conversions, builtin call result types, and deferred evaluation-context state.

Builtin handlers integrate with call checking by validating argument count/types, applying default conversions, mutating `CallExpr` arguments, and assigning the resulting call type.

**Risks And Edge Cases**

- Many checks intentionally skip dependent, unevaluated, macro, template-instantiation, or system-header cases to avoid false positives.
- `AnalyzeImplicitConversions` uses an explicit work list to avoid deep recursion, but several visitors still rely on controlled recursion and `runWithSufficientStackSpace`.
- `SequenceChecker` has complex C++ standard-version behavior; changing traversal order or sequencing regions can alter warnings for expressions whose definedness changed in C++17.
- Alignment inference is conservative. It falls back to pointee type alignment when base/offset tracking fails.
- Array bounds checks handle flexible arrays, unknown-size types, void pointer arithmetic, address-space width, one-past-end pointer arithmetic, and macro/system-header suppression.
- Packed-member diagnostics defer warnings through `currentEvaluationContext().MisalignedMembers`; callers can discard warnings when the resulting address is converted to a sufficiently weak type.
- Type-tag checking treats plain `char` as compatible with signed/unsigned char depending on target char signedness, despite distinct C++ types.
- Matrix load/store builtins mutate arguments after conversion and return `DependentTy` early for type-dependent expressions.

**Study Notes**

- Start with `Sema::CheckCompletedExpr`; it shows the high-level lifecycle for expression diagnostics.
- Read `AnalyzeImplicitConversions` as a work-list AST traversal with special handling for conditionals, comma expressions, explicit casts, pseudo-object expressions, assignments, comparisons, logical operators, and HLSL out arguments.
- `SequenceChecker` is the densest part: understand `UsageKind`, `UsageInfo`, `SequenceTree::Seq`, and the pre/post use-modification hooks before studying individual `Visit*` methods.
- The array-access checker has two modes: direct `BaseExpr + IndexExpr` checking and recursive expression peeling via `CheckArrayAccess(const Expr *)`.
- Builtin matrix functions are good examples of Clang Sema style: check feature flag, check argument count, perform conversions, handle dependent types, validate semantic constraints, set final `CallExpr` type.
