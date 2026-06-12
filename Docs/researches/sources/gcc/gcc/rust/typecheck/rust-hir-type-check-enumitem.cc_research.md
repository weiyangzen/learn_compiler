# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-enumitem.cc

## Purpose
This file resolves one enum variant at a time into a typed `TyTy::VariantDef`, including synthesized discriminant expressions for variants that do not specify one explicitly.

## Important APIs/data structures
- `TypeCheckEnumItem::Resolve(...)` dispatches by enum item kind.
- Plain and tuple/struct variants synthesize a `HIR::LiteralExpr` discriminant from `last_discriminant`.
- Tuple and struct variants build vectors of `TyTy::StructFieldType*`.
- `RustIdent` and canonical path lookup tie the variant to name-resolution identity.

## Control flow
- Each visit method first checks for discriminant overflow (`INT64_MAX`).
- Named, tuple, and struct variants synthesize an implicit integer literal discriminant, look up `isize`, create any field types, derive a canonical path, and allocate a `TyTy::VariantDef`.
- `EnumItemDiscriminant` instead resolves the user expression, forces it to unify with an `isize` type, clones the explicit discriminant expression into the variant, and records the canonical path.

## Dependencies
- Uses `TypeCheckExpr`, `TypeCheckType`, `ImmutableNameResolutionContext`, `TypeCheckContext`, and `TyTy` ADT/field classes.

## Integration points
- Feeds enum ADT construction elsewhere in the type checker.
- Also registers field types and discriminant-expression types in context for later phases.

## Risks
- The implicit discriminant literal is created as `i64` text but unified through `isize` handling; that split is intentional but delicate.
- Enum repr customization is not handled here directly; this file assumes the discriminant type-checking path centered on `isize`.

## Test/build signals
- Signals include rejection of too-large discriminants, correct typing of explicit discriminant expressions, and correct field typing for tuple/struct variants.
