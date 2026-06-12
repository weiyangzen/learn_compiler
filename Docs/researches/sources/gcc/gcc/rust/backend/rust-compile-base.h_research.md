# Research: sources/gcc/gcc/rust/backend/rust-compile-base.h

## Purpose
This header defines `HIRCompileBase`, the shared utility base class used by most Rust backend lowering passes. It centralizes address-taking, coercions, const-expression lowering, function compilation, attribute/ABI setup, adjustment resolution, and trait-object support.

## Important APIs/Data Structures
- Static helpers: `address_expression`, `compile_constant_expr`, and `query_compile_const_expr`.
- Function-lowering APIs: `compile_function_body`, `compile_constant_item`, `compile_function`, and `setup_fndecl`.
- Conversion/coercion APIs: `coercion_site`, `resolve_adjustements`, `resolve_deref_adjustment`, `resolve_unsized_*`, and `coerce_to_dyn_object`.
- Dispatch-related helpers: `query_compile`, `resolve_method_address`, and `compute_address_for_trait_item`.
- Utility outputs include `unit_expression`, `named_constant_expression`, and indirect/address expressions.

## Control Flow
- Concrete lowering visitors inherit from this base and call its helpers while walking HIR.
- The base expects a live `Context*` and uses it to resolve types, emit statements, manage scopes, and cache declarations.
- Many higher-level lowering passes are thin wrappers around these shared operations, especially function/constant compilation and adjustment handling.

## Dependencies
- Depends directly on `rust-compile-context.h`, so it sees the central backend state and symbol caches.
- References many frontend/backend concepts: HIR nodes, TyTy types, canonical paths, attributes, ABI values, and GCC `tree` nodes.

## Integration Points
- Used by expression, block, item, extern-item, asm, impl-item, and parameter compilers.
- Encapsulates the contract between Rust semantic analysis (`TyTy`, resolver adjustments, canonical paths) and GCC tree generation.
- Function declarations prepared here are later written out by `Context::write_to_backend()`.

## Risks
- The class owns a large cross-cutting surface area, so behavior changes here can destabilize most backend passes at once.
- Several declared helpers depend on external semantic preconditions, especially trait resolution and adjustment lists.
- Because it mixes statement emission, symbol creation, and semantic coercions, bugs can be hard to localize.

## Test/Build Signals
- This file is an architectural hub: compile failures here usually cascade across many backend units.
- Correctness is exercised indirectly by nearly every Rust codegen path rather than a dedicated isolated test.
