# Research: sources/gcc/gcc/rust/expand/rust-derive-hash.cc

## Purpose
Implements builtin `#[derive(Hash)]` by generating a `hash` method that feeds each field, and enum discriminants when needed, into `core::hash::Hash::hash`.

## Important APIs/Data Structures
- `hash_call(value)`: builds `core::hash::Hash::hash(value, #state)`.
- `hash_fn(block)`: builds `fn hash<#__H: Hasher>(&self, #state: &mut #__H)`.
- `hash_impl(...)`: wraps the method in a `Hash` impl with generic `Hash` bounds.
- `match_enum_tuple` and `match_enum_struct`: build enum `match` arms that destructure payloads and hash each bound field.
- Static names `#state`, `#__H`, and `#discr`: compiler-generated temporary identifiers.

## Control Flow
For structs and tuple structs, the visitor emits one statement per field calling `Hash::hash` on a reference to the field. For enums it first computes and hashes a discriminant value, then matches on `self` to hash variant payload fields, with an explicit wildcard arm for data-less variants. The final impl adds `Hash` bounds to type parameters via `setup_impl_generics`. Unions are rejected immediately.

## Dependencies
- `rust-derive-hash.h`, `rust-ast.h`, `rust-expr.h`, `rust-item.h`, `rust-path.h`, `rust-pattern.h`, `rust-stmt.h`, `rust-system.h`.
- Uses discriminant helpers from the shared builder.

## Integration Points
- Selected from `rust-derive.cc` for `BuiltinMacro::Hash`.
- Generated methods interact with the later trait system to ensure nested types implement `Hash`.

## Risks
- The struct-variant matcher uses direct field names as pattern binders; if the AST builder distinguishes shorthand from bound patterns differently, hashing could target the wrong expression shape.
- Hashing discriminants before payloads matches Rust’s usual strategy, but correctness depends on the builder’s discriminant expression semantics.
- Union support is rejected at expansion time, so callers must handle an error path with no generated item.

## Test/Build Signals
- Emits `rust_error_at` for unions.
- The generated function’s generic hasher parameter and per-field hash statements are the main observable build products.
- Comments in the enum path document intended output shape, which is useful when comparing generated AST or debug dumps.
