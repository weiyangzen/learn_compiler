# Research: sources/gcc/gcc/rust/backend/rust-compile-item.cc

## Purpose
This file implements lowering for top-level Rust items: statics, constants, functions, impl blocks, extern blocks, modules, and ADT item declarations. It is the main bridge from resolved HIR items to backend declarations and on-demand monomorphized code generation.

## Important APIs/Data Structures
- `visit(HIR::StaticItem&)` lowers Rust statics by compiling the initializer as a const item, creating a backend global variable, and caching the declaration.
- `visit(HIR::ConstantItem&)` lowers constants, including special handling when a constant’s type is itself a function item requiring a concrete instantiation.
- `visit(HIR::Function&)` is the main top-level function-lowering path, including monomorphization, associated-type setup, cache lookup, const-context management, and delegation to `compile_function()`.
- `visit(HIR::ImplBlock&)`, `visit(HIR::ExternBlock&)`, and `visit(HIR::Module&)` dispatch into impl-item, extern-item, or recursive item lowering.
- ADT item visitors (`TupleStruct`, `Enum`, `Union`, `StructStruct`) force backend type materialization for concrete types.

## Control Flow
- Static/constant lowering resolves item and expression types, computes canonical paths through immutable name resolution, enters const context, lowers the value, caches the declaration/expression, and returns a reference.
- Function lowering resolves the TyTy function type, handles substitution/monomorphization and trait-item special cases, reuses cached compiled functions when possible, optionally overrides substitution context, enters const context for `const fn`, determines whether the function is a root item, and then calls `compile_function()`.
- Impl and module lowering are mostly dispatch loops over child items.
- ADT item lowering only materializes types when the resolved type is already concrete.

## Dependencies
- Uses impl-item and extern-item lowering, substitution mapping, type utilities, and immutable name resolution.
- Depends on `HIRCompileBase` helpers for constant/function lowering and on `Context` caches for reuse.

## Integration Points
- On-demand method resolution paths call back into this file to compile functions that were referenced before being emitted.
- Global/static/const declarations created here populate `Context` collections later written into GCC.
- ADT materialization links frontend item declarations to backend type layout generation.

## Risks
- Generic functions and constants require careful `concrete` handling; if absent, some items intentionally do nothing until instantiated.
- Function lowering contains multiple trait-specific and substitution-specific branches, so cache identity bugs can create duplicate or missing monomorphized functions.
- Several failure paths rely on `rust_assert` after semantic analysis, limiting graceful recovery.

## Test/Build Signals
- Uses both diagnostics (`rust_error_at`, `rust_fatal_error`) and assertion checks.
- Root-item codegen, generic monomorphization tests, const/static initialization tests, and impl/extern integration tests are the main signals for this file.
