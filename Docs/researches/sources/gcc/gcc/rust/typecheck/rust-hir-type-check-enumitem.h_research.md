# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-enumitem.h

## Purpose
This header declares the resolver for individual enum items. It converts HIR enum variants into `TyTy::VariantDef` objects and computes discriminant behavior.

## Important APIs/data structures
- `TypeCheckEnumItem::Resolve(...)` is the public entry point.
- Visitor-style overloads handle plain, discriminant, tuple, and struct enum items.
- The class stores the output `TyTy::VariantDef*` and the previous discriminant value.

## Control flow
- Callers provide the last discriminant, and the resolver dispatches to the appropriate visit method based on `HIR::EnumItemKind`.

## Dependencies
- Depends on `TypeCheckBase` and full HIR enum item definitions.

## Integration points
- Used while building `TyTy::ADTType` representations for enums.

## Risks
- Discriminant sequencing and field-type insertion are centralized here, so enum layout/type bugs will often root back to this file.

## Test/build signals
- Signals include correct tuple/struct variant field typing and correct explicit/implicit discriminant handling.
