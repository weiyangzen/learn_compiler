# Research: sources/gcc/gcc/rust/expand/rust-derive-partial-eq.cc

## Purpose
Implements builtin `#[derive(PartialEq)]` by generating a runtime `eq` method plus a structural marker-trait impl.

## Important APIs/Data Structures
- `partialeq_impls(...)`: returns both the `PartialEq` impl and `StructuralPartialEq`.
- `eq_fn(block, type_name)`: emits `fn eq(&self, other: &Self) -> bool`.
- `build_eq_expression(fields)`: chains field comparisons using logical `&&`.
- `match_enum_identifier`, `match_enum_tuple`, `match_enum_struct`: build enum variant-specific equality arms.
- Static temporaries `#self_discr` and `#other_discr`: discriminant locals for enum fallback comparison.

## Control Flow
For structs and tuple structs, the visitor gathers `SelfOther` pairs and feeds them to `build_eq_expression`; empty aggregates become `true`. For enums, the file creates discriminant locals for `self` and `other`, builds match arms for tuple and struct variants via `EnumMatchBuilder`, and adds a wildcard arm that compares discriminants when variants differ or are data-less. `partialeq_impls` adds a `PartialEq` bound to type generics for the real impl but emits `StructuralPartialEq` without extra bounds. Unions are rejected.

## Dependencies
- `rust-derive-partial-eq.h`, `rust-ast.h`, `rust-expr.h`, `rust-item.h`, `rust-operators.h`, `rust-path.h`, `rust-pattern.h`, `rust-system.h`.
- Shared compare helpers from `rust-derive-cmp-common.h`.

## Integration Points
- Selected from `rust-derive.cc` for `BuiltinMacro::PartialEq`.
- Pairs naturally with `DeriveEq`, which handles total-equality assertions rather than runtime comparison logic.

## Risks
- `match_enum_identifier` exists but the enum visitor no longer uses it because discriminant comparison handles data-less variants; stale helper code could drift from actual behavior.
- The wildcard arm returns `self_discr == other_discr`, so correctness depends on the builder’s discriminant-value semantics.
- Union rejection happens during expansion, not in later type checking.

## Test/Build Signals
- Emits `rust_error_at` for unions.
- The generated code shape is easy to recognize in AST dumps: `eq` method, discriminant locals for enums, and a companion `StructuralPartialEq` impl.
- There are no explicit tests in-file, so diagnostics and generated AST shape are the primary signals.
