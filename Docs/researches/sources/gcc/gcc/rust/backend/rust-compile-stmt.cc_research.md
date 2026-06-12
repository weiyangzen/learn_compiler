# Research: sources/gcc/gcc/rust/backend/rust-compile-stmt.cc

## Purpose
Lowers HIR statements into backend trees, with real logic only for expression statements and `let` statements.

## Important APIs/Data Structures
- `CompileStmt::Compile(HIR::Stmt *stmt, Context *ctx)` is the single entry point and returns the translated `tree`.
- `visit(HIR::ExprStmt&)` delegates directly to `CompileExpr::Compile`.
- `visit(HIR::LetStmt&)` coordinates type lookup, variable declaration emission, optional initializer compilation, coercion, and pattern-based initialization.
- Uses `CompileVarDecl`, `CompilePatternLet`, and `TyTyResolveCompile`.

## Control Flow
- The static entry point constructs a visitor, dispatches `accept_vis`, and returns the stored `translated` tree.
- For `let`, the code first fetches the pattern’s type from the type context, then allocates the local declaration(s) in the current function scope.
- If there is no initializer, declaration setup is the end of the path.
- With an initializer, the file compiles the RHS expression, looks up its actual type, applies coercions through `HIRCompileBase::coercion_site`, and finally delegates destructuring stores to `CompilePatternLet`.

## Dependencies
- Depends on `rust-compile-expr.h` for expression lowering.
- Depends on `rust-compile-type.h` for lowering the declared type.
- Depends on `rust-compile-var-decl.h` and `rust-compile-pattern.h` to split declaration creation from assignment/destructuring.
- Uses function context state from `Context::peek_fn()` and type lookups from `ctx->get_tyctx()`.

## Integration Points
- Statement lowering is the entry point that connects local variable declarations with pattern codegen.
- `CompileVarDecl` inserts the declarations into `Context`; `CompilePatternLet` then looks them up again when emitting initializers.
- Coercion logic is shared with broader expression compilation through `HIRCompileBase`.

## Risks
- A missing type lookup triggers `rust_fatal_error`, so frontend/backend desynchronization around `let` typing is not recoverable here.
- The function assumes `CompileExpr::Compile` returns `nullptr` on some failures and comments that `error_mark_node` would be cleaner, which signals an inconsistent error contract.
- Unsupported pattern kinds in `CompilePatternLet` are only detected after declarations and RHS compilation have already happened.

## Test/Build Signals
- Useful tests are plain expression statements, uninitialized `let`, tuple destructuring `let`, coercing `let` initializers, and unsupported pattern diagnostics.
- Failures here commonly appear as missing local declarations, wrong coercions, or uninitialized pattern bindings inside generated function bodies.
