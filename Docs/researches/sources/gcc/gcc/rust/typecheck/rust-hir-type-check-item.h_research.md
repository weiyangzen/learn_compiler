# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-item.h

## Purpose
`rust-hir-type-check-item.h` declares `TypeCheckItem`, the top-level HIR item visitor used to resolve Rust items into TyTy types and to mediate impl-block specific helper flows.

## Important APIs/Data Structures
- Public entry points are `Resolve`, `ResolveImplItem`, `ResolveImplBlockSelf`, and `ResolveImplBlockSelfWithInference`.
- Visitor coverage includes modules, functions, aliases, structs, enums, unions, statics, constants, impl blocks, extern blocks, traits, and extern crates.
- Protected helpers expose impl-specific internals:
  - `resolve_impl_block_substitutions`
  - `validate_trait_impl_block`
  - `resolve_impl_item`
  - `resolve_impl_block_self`
- The class stores one result pointer, `infered`, for the currently visited item.

## Control Flow
The header suggests a layered resolver:
- ordinary item entry goes through `Resolve`;
- impl-specific callers can bypass full item dispatch and directly request self-type or impl-item typing;
- trait impl validation is a post-pass over resolved impl items using the same substitution/self context.
`UseDeclaration` is intentionally a no-op, which reflects that name resolution has already handled it before type checking.

## Dependencies
- Shared context/helpers from `TypeCheckBase`.
- HIR visitor interfaces from `rust-hir-visitor.h`.
- TyTy substitution and region-constraint types through the base header.

## Integration Points
This interface is consumed by crate-level resolution, statement resolution, query-based lazy lookup, and path/type probing logic that needs impl block self types with or without inferred substitutions. It is one of the main public facades of the Rust type checker.

## Risks
- The header exposes many item kinds but only one `infered` slot, so implementations must be disciplined about setting it or intentionally leaving it unused for recursive container nodes such as modules.
- Impl helper APIs return raw pointers and move-capable substitution state, which makes ownership and caching assumptions implicit rather than explicit.
- No-op handling for `UseDeclaration` and some derived nodes means callers must understand that not every HIR node kind gets a meaningful type result from this visitor.

## Test/Build Signals
The separation between general item resolution and impl-specific helpers is itself a signal that tests likely exercise both eager item typing and lazy query-based impl probing. The presence of `ResolveImplBlockSelfWithInference` especially points to method/path resolution tests that need partially instantiated impl signatures.
