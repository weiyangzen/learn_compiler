## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprScalar.cpp`

Purpose: scalar-expression lowering from Clang AST `Expr` nodes into CIR/MLIR values. `ScalarExprEmitter` is the main visitor, used by `CIRGenFunction::emitScalarExpr`, `emitPromotedScalarExpr`, `emitScalarConversion`, and compound-assignment helpers.

Important symbols/configuration:
- `BinOpInfo`: packages lowered operands, source range, AST/computation types, opcode, FP options, and original expr. Helper predicates (`isDivRemOp`, `mayHaveIntegerOverflow`, `isFixedPointOp`) drive overflow/special-case handling.
- `ScalarExprEmitter : StmtVisitor<..., mlir::Value>`: central dispatcher with many `Visit*` handlers for literals, casts, unary/binary ops, conditional operators, init lists, calls, lvalue loads, and C++/coroutine constructs.
- Conversion path:
  - `emitConversionToBool`, `emitScalarCast`, `emitScalarConversion`, `emitComplexToScalarConversion`.
  - `ScalarConversionOpts` threads sanitizer-related policy flags, but many checks still end in `errorNYI`.
- Arithmetic path:
  - `emitMul/Add/Sub/Div/Rem/Shl/Shr/And/Xor/Or`.
  - Signed overflow behavior is keyed off `LangOptions::getSignedOverflowBehavior()` and sanitizer flags.
  - Pointer arithmetic is split to `emitPointerArithmetic`, including VLA scaling and null-pointer-arithmetic extension handling.
- Control-flow lowering:
  - Logical `&&`/`||` use `cir::TernaryOp` for short-circuiting on scalars and elementwise compares on vectors.
  - `VisitAbstractConditionalOperator` selects between constant-fold elimination, vector ternary ops, plain `select`, or region-based `cir::TernaryOp`.
- Cast lowering:
  - `VisitCastExpr` covers many Clang `CastKind`s, including bitcasts, addrspace conversion, integer/pointer casts, base/derived conversions, member pointers, vector splats, and null casts.

Dependencies:
- Internal CIR codegen pieces: `CIRGenFunction`, `CIRGenConstantEmitter`, `CIRGenValue`, `CIRGenModule`, `CIRGenBuilderTy`.
- Clang AST/Sema-facing types: `Expr`, `BinaryOperator`, `UnaryOperator`, `QualType`, `ASTContext`, language/codegen/sanitizer options.
- CIR/MLIR dialect ops/types: `cir::ConstantOp`, `cir::CastOp`, `cir::Vec*` ops, `cir::TernaryOp`, `cir::PtrStrideOp`, `cir::PtrDiffOp`, `cir::Assorted arithmetic/logical ops`.

Integration role:
- This is the expression-side frontend for CIR lowering: statements and lvalues are delegated back into `CIRGenFunction`, while scalar rvalues are materialized here.
- It bridges Clang semantic distinctions into CIR-specific typing requirements, especially for bools, vectors, complex values, pointer arithmetic, and source-located operations.
- The file also exposes the public `CIRGenFunction` entry points at the bottom, making it part of the per-function lowering surface.

Risks:
- Large surface area is still NYI: many Objective-C paths, fixed-point operations, sanitizer instrumentation, matrix/scalable-vector support, some member-pointer and address-space cases, strict-vtable-pointer handling, OpenCL special cases, and several cleanup/cast edge cases.
- Overflow handling is intentionally incomplete: `mayHaveIntegerOverflow()` currently always returns true for constants, many sanitizer branches just report NYI, and some comments note divergence from classic LLVM codegen.
- Several conversions rely on later lowering passes for correctness/optimization, e.g. pointer-to-bool comments and same-size cast simplifications.
- Bool/int typing is delicate; the file already contains special repairs like `VisitMemberExpr` emitting `!cir.bool` instead of raw `i1`-style integer attrs.

Study notes:
- Read this together with classic `clang/lib/CodeGen/CGExprScalar.cpp`; many comments explicitly call out intentional divergence or future sharing points.
- The most important execution paths to trace are `emitScalarExpr -> Visit*`, `emitBinOps -> emit{Add/Sub/...}`, and `VisitCastExpr -> emitScalarConversion`.
- Short-circuit and ternary lowering are worth special attention because they mix cleanup scopes, region builders, and yield-type repair.
- Repeated `MissingFeatures`/`errorNYI` checks are a useful map of current CIR backend gaps.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenFunction.cpp`

Purpose: per-function CIR codegen state and orchestration. This file owns function setup/teardown, source-location synthesis, lexical-scope cleanup behavior, parameter/return-slot setup, function body generation, VLA bookkeeping, and generic lvalue/pseudo-object helpers.

Important symbols/configuration:
- `CIRGenFunction`: constructor wires module/builder/type cache and EH stack; most methods here are lifecycle/state utilities rather than direct expression lowering.
- Type/evaluation helpers:
  - `getEvaluationKind(QualType)`: classifies AST types into scalar/complex/aggregate for CIR generation.
  - `convertType`, `convertTypeForMem`, `getLoc(SourceLocation/SourceRange)`.
- Constant-fold/label helpers:
  - `containsLabel`, `constantFoldsToBool`, `constantFoldsToSimpleInteger`.
- Scope/return management:
  - `LexicalScope::cleanup`, `emitReturn`, `emitImplicitReturn`, `getClosestTryParent`.
  - Handles return-block emission, cleanup-scope popping, region-aware `cir.yield`, and non-void fallthrough policy (`trap`/`unreachable`/`return`) based on language and codegen options.
- Prolog/function generation:
  - `emitFunctionProlog`, `startFunction`, `finishFunction`, `generateCode`.
  - Sets up allocas/symbol table for params, return slot, implicit-return-zero init, C++ implicit `this`, lambda captures, variably modified types, and special function-body paths.
- C++ special-member handling:
  - `emitConstructorBody`, `emitDestructorBody`, plus ABI-driven `buildFunctionArgList`.
- Misc lowering utilities:
  - `emitLValue` dispatcher for many AST classes.
  - `emitNullInitialization`, `emitArrayLength`, `instantiateIndirectGotoBlock`, `emitAlignmentAssumption`, `emitVariablyModifiedType`, `getVLASize`, `getVLAElements1D`, `emitVAListRef`.
  - `emitPseudoObjectExpr` underlies `emitPseudoObjectRValue/LValue`.

Dependencies:
- Internal CIR pieces: `CIRGenModule`, `CIRGenCXXABI`, `CIRGenCall`, `CIRGenValue`, cleanup/EH machinery, builder/type cache/runtime hooks.
- Clang AST and ABI-facing classes: `FunctionDecl`, `CXXMethodDecl`, ctor/dtor decls, `Stmt`, `Expr`, attrs, `GlobalDecl`, `LangOptions`.
- MLIR/CIR IR constructs: `cir::FuncOp`, `cir::ReturnOp`, `cir::CleanupScopeOp`, `cir::YieldOp`, `cir::BrOp`, `cir::IndirectBrOp`, `cir::TrapOp`, `cir::UnreachableOp`.

Integration role:
- This is the control center for lowering one function definition into a CIR `FuncOp`.
- Expression/statement emitters call back into it for typing, storage, source locations, cleanups, ABI hooks, and target-specific behavior.
- It mediates between Clang semantic models and CIR structural requirements: region-based scopes, explicit return slots, indirect goto block-address resolution, and function-level FP option state.

Risks:
- Many advanced/runtime-sensitive areas remain NYI: naked functions, sanitizer-heavy paths, debug info, several cleanup/try-body cases, vtable initialization, some ABI features (`this return`, `most derived return`), captured VLA handling, non-zero-initializable null init, and some array-length fallback cases.
- `getLoc` depends on valid source data or inherited `currSrcLoc`; invalid AST locations are tolerated but can degrade diagnostics/IR provenance.
- Cleanup logic is structurally subtle: `LexicalScope::cleanup` repositions insertion points across nested regions and patches terminators/yields. This is a likely hotspot for malformed-region bugs.
- `generateCode` verifies the function body before `finishFunction`; failures in late cleanup/finalization logic may not be caught by that earlier verification step.

Study notes:
- Read this as the companion to `CIRGenExprScalar.cpp`: that file emits scalar values, this file provides the per-function environment they depend on.
- The highest-value paths to trace are `generateCode -> startFunction -> emitFunctionBody -> finishFunction`, and `LexicalScope::cleanup`.
- For ABI/C++ behavior, `buildFunctionArgList`, `emitFunctionProlog`, constructor/destructor body emitters, and lambda `this`-capture handling are the key entry points.
- VLA support is localized and explicit here; `emitVariablyModifiedType` plus `getVLASize` explain how size expressions are cached and reused.
