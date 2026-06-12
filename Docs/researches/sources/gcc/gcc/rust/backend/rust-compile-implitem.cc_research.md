# Research: sources/gcc/gcc/rust/backend/rust-compile-implitem.cc

## Purpose
This file implements lowering for trait-associated constants and trait functions, especially default trait items that must be compiled once a concrete receiver/type context is known.

## Important APIs/Data Structures
- `CompileTraitItem::visit(HIR::TraitItemConst&)` lowers trait constants via `compile_constant_item()` and caches the resulting `CONST_DECL`.
- `CompileTraitItem::visit(HIR::TraitItemFunc&)` lowers default trait methods by monomorphizing the concrete `TyTy::FnType`, reusing existing compiled declarations when possible, and otherwise calling `compile_function()`.

## Control Flow
- Trait constants:
- Assert that a concrete type is available.
- Build the canonical path from immutable name resolution.
- Resolve the expression type and compile the constant expression.
- Cache successful results in `Context`.
- Trait functions:
- Require that the trait item has a definition.
- Monomorphize the concrete function type.
- Check whether the function was already compiled and fully completed; if so, reuse it.
- Otherwise override substitution context if needed, compute the canonical path, synthesize a public visibility placeholder, and lower the function body with `compile_function()`.

## Dependencies
- Relies on `Resolver2_0::ImmutableNameResolutionContext`, `TyTy::FnType`, `compile_constant_item`, and `compile_function`.
- Uses `Context` caches for constant and function reuse.

## Integration Points
- Invoked when default trait items are selected during method resolution in `rust-compile-base.cc`.
- Shares compiled declarations with normal item lowering through the same `Context`.

## Risks
- Visibility is currently hardcoded to public with an explicit `FIXME`, so metadata may not accurately reflect trait-item visibility semantics.
- Correct reuse depends on `function_completed()` and cache consistency.
- Trait functions without definitions are asserted away rather than gracefully handled here.

## Test/Build Signals
- Uses `rust_assert` heavily for semantic preconditions.
- Failures in query mode are escalated by the caller through `rust_internal_error_at`.
- Trait default method and associated constant tests are the main behavioral signal for this unit.
