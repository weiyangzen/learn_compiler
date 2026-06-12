# Research: sources/gcc/gcc/rust/backend/rust-compile-var-decl.h

## Purpose
Defines inline logic for creating local variable declarations corresponding to Rust pattern bindings, before any initializer/destructuring stores are emitted.

## Important APIs/Data Structures
- `CompileVarDecl::compile(tree fndecl, tree translated_type, HIR::Pattern *pattern, Context *ctx)` returns the `Bvariable*` objects created for the pattern.
- `visit(HIR::IdentifierPattern&)` emits a `VAR_DECL`, links it into the current `BIND_EXPR`/`BLOCK`, preserves it from GC, wraps it in `Bvariable`, and inserts it into `Context`.
- `visit(HIR::TuplePattern&)` recursively allocates declarations for each tuple subpattern based on `TYPE_FIELDS(translated_type)`.
- Uses `translated_type`, `fndecl`, `vars`, and `Context` as the main working state.

## Control Flow
- The static entry point constructs a visitor and dispatches on the pattern.
- Identifier patterns optionally make the type immutable, create the declaration, register it, and then recurse into any subpattern.
- Tuple patterns branch between `NO_REST` and `HAS_REST` forms, walking low and high field ranges around the omitted rest section.
- All other pattern kinds are explicit no-ops, leaving declaration generation to the currently supported binding-bearing forms.

## Dependencies
- Depends on `rust-compile-base.h` and `rust-hir-visitor.h`.
- Uses GCC binding/block primitives directly: `build_decl`, `DECL_CONTEXT`, `BLOCK_VARS`, `BIND_EXPR_VARS`, and `TREE_CODE`.
- Depends on `Context::insert_var_decl` so later codegen stages can find the declarations by `HirId`.

## Integration Points
- `CompileStmt::visit(HIR::LetStmt&)` calls this before any initializer is compiled.
- `CompilePatternLet` later looks up the inserted declarations and emits `init_statement`s into them.
- Path resolution can reuse the inserted local declarations through normal context lookup.

## Risks
- This file lives entirely in a header, so every include site recompiles substantial logic and must remain consistent with GCC internal APIs.
- It only allocates declarations for identifier and tuple patterns; broader destructuring support depends on other passes and remains structurally partial here.
- The tuple logic assumes the translated tuple type is a `RECORD_TYPE` with field order matching HIR subpattern order.

## Test/Build Signals
- Strong tests are immutable vs mutable identifiers, nested tuple patterns with rest, and bindings that also carry subpatterns.
- Failures usually manifest as missing locals in later expression/path resolution or malformed block variable chains in GCC trees.
