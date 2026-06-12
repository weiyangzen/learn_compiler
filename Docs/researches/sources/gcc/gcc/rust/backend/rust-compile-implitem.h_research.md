# Research: sources/gcc/gcc/rust/backend/rust-compile-implitem.h

## Purpose
This header declares lowering entrypoints for Rust impl items and trait items. It adapts impl-item compilation onto the existing item-compilation pipeline and provides a separate visitor for trait-item definitions/defaults.

## Important APIs/Data Structures
- `CompileInherentImplItem::Compile()` is a thin proxy over `CompileItem` for `HIR::ImplItem`.
- `CompileTraitItem::Compile()` lowers `HIR::TraitItem` using a concrete TyTy item type and optional query-mode diagnostics.
- `CompileTraitItem` implements `HIRTraitItemVisitor` with handlers for trait constants and trait functions.

## Control Flow
- Inherent impl items reuse the same base machinery as top-level items.
- Trait-item compilation constructs a short-lived visitor, dispatches on the item kind, and returns a backend reference or `error_mark_node`.
- Query mode turns failure into an internal error at the reference location.

## Dependencies
- Includes `rust-compile-item.h`, so it inherits the full item-lowering dependency set.
- Uses HIR trait-item visitors, concrete TyTy types, and GCC tree references.

## Integration Points
- Called from item lowering, method resolution, and trait default-resolution paths in `rust-compile-base.cc`.
- Bridges trait-item semantics into the normal backend function/constant compilation code.

## Risks
- Trait-item lowering requires a concrete instantiated item type; missing or wrong `concrete` values will break compilation.
- Only const and function trait items are handled here; associated types are ignored in this unit.

## Test/Build Signals
- Query mode’s `rust_internal_error_at` is a strong signal that some callers expect trait item compilation to be total once resolution succeeds.
- Coverage should come from trait default-method/const tests and impl-method call lowering.
