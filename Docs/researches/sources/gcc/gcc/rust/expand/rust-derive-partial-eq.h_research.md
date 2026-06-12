# Research: sources/gcc/gcc/rust/expand/rust-derive-partial-eq.h

## Purpose
Declares the builtin `PartialEq` derive visitor and the helper interface for synthesizing equality expressions and enum match arms.

## Important APIs/Data Structures
- `class DerivePartialEq : DeriveVisitor`.
- `partialeq_impls(...)`: returns both `PartialEq` and `StructuralPartialEq`.
- `eq_fn(...)`: associated method generator.
- `build_eq_expression(...)`: boolean conjunction builder over `SelfOther` pairs.
- `match_enum_identifier`, `match_enum_tuple`, `match_enum_struct`: enum arm helpers.
- Static names `self_discr` and `other_discr`.

## Control Flow
The interface points to a split design: aggregate-level visitors collect member pairs or variant information, helper functions build comparison expressions, and `partialeq_impls` packages the result into the two emitted impl items.

## Dependencies
- `rust-derive.h`, `rust-path.h`, and `rust-derive-cmp-common.h`.
- Depends on AST items, patterns, expressions, blocks, and generics through inherited types.

## Integration Points
- Entered via builtin derive dispatch in `rust-derive.cc`.
- Shares field-pair and enum-match abstractions with `DeriveOrd`.

## Risks
- Multiple output items require careful insertion ordering from expansion callers.
- The presence of both direct enum helpers and shared compare helpers means maintenance can drift if one path is updated and the other is not.

## Test/Build Signals
No file-local tests appear. The main signals are successful emission of the `eq` method and structural marker impl, plus diagnostics for unsupported unions in the implementation.
