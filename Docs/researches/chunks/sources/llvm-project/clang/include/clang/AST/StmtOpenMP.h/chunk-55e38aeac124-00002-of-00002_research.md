## `sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h`

This chunk is the tail of Clang’s OpenMP AST statement/directive declarations. It defines creation and LLVM casting support for a few OpenMP directive AST node types.

Purpose:
- Declares factory APIs and RTTI hooks for OpenMP directive AST classes.
- Provides custom `llvm::CastInfo` specializations so `clang::Stmt *` can be safely cast to `OMPLoopTransformationDirective *` despite multiple inheritance.

Important symbols:
- `OMPErrorDirective`
  - Exposes `Create(...)` and `CreateEmpty(...)`.
  - Represents `#pragma omp error`.
  - Uses `classof` to identify `OMPErrorDirectiveClass`.
- `OMPAssumeDirective final : public OMPExecutableDirective`
  - Represents `#pragma omp assume`.
  - Comment notes it is not truly executable, but uses `OMPExecutableDirective` for convenience.
  - Constructors initialize the base with `OMPAssumeDirectiveClass` and `llvm::omp::OMPD_assume`.
  - `Create(...)` accepts clauses plus an associated `Stmt *AStmt`.
  - `CreateEmpty(...)` supports deserialization or placeholder construction.
  - `classof` checks for `OMPAssumeDirectiveClass`.
- `llvm::CastInfo<clang::OMPLoopTransformationDirective, clang::Stmt *>`
  - Overrides default LLVM casting behavior.
  - `isPossible` delegates to `OMPLoopTransformationDirective::classof(T)`.
  - `doCast` handles known concrete subclasses:
    - `OMPCanonicalLoopNestTransformationDirective`
    - `OMPCanonicalLoopSequenceTransformationDirective`
  - Uses `static_cast` from the concrete subclass to the multiple-inheritance base.
  - Calls `llvm_unreachable("unexpected type")` for impossible classof/cast mismatches.
- Const overload:
  - `CastInfo<..., const clang::Stmt *>` forwards through `ConstStrippingForwardingCast`.

Dependencies and integration:
- Depends on Clang AST infrastructure: `Stmt`, `ASTContext`, `SourceLocation`, `OMPClause`, `EmptyShell`, `ASTStmtReader`.
- Depends on LLVM support casting utilities: `CastInfo`, `dyn_cast`, `NullableValueCastFailed`, `DefaultDoCastIfPossible`, `ConstStrippingForwardingCast`, `llvm_unreachable`.
- Integrates OpenMP directive nodes into Clang’s statement hierarchy and LLVM-style RTTI/casting system.
- The custom `CastInfo` is ABI/layout relevant: it avoids unsafe C-style casts in a multiple-inheritance hierarchy.

Risks:
- `OMPLoopTransformationDirective::classof(T)` must stay aligned with the concrete subclasses handled in `doCast`; adding a new subclass without updating this specialization would hit `llvm_unreachable`.
- `OMPAssumeDirective` being modeled as an executable directive is explicitly a convenience choice; downstream code must not blindly assume all `OMPExecutableDirective` instances are semantically executable.
- Factory declarations imply allocation/layout behavior elsewhere; correctness depends on matching storage for clauses and associated statements in unavailable implementation.

Study notes:
- Pay attention to Clang’s pattern of private constructors plus static `Create`/`CreateEmpty` methods for AST nodes.
- `EmptyShell` constructors are commonly used by AST deserialization.
- This chunk shows why LLVM casting sometimes needs customization: multiple inheritance can make generic pointer casts incorrect unless routed through the exact concrete subclass.
