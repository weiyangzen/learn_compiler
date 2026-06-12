# Research: sources/gcc/gcc/rust/expand/rust-derive-default.cc

## Purpose
Implements builtin `#[derive(Default)]` expansion for structs and tuple structs by generating field-wise calls to `Default::default()`.

## Important APIs/Data Structures
- `default_call(type)`: builds `<type as core::default::Default>::default()`.
- `default_fn(return_expr)`: emits `fn default() -> Self { ... }`.
- `default_impl(...)`: wraps the method in `impl core::default::Default for <type>`.
- `visit_struct`, `visit_tuple`, `visit_enum`, `visit_union`: item-shape logic.

## Control Flow
`go` dispatches on item kind. For unit structs it emits `TypeName {}` as the return expression. For ordinary structs it reconstructs each field type, builds `Default::default()` calls, and synthesizes a struct literal. For tuple structs it generates a constructor call with one default expression per field. It rejects enums with `E0665` and unions with a dedicated diagnostic. The final impl adds `Default` bounds to generic type parameters through `setup_impl_generics`.

## Dependencies
- `rust-derive-default.h`, `rust-ast.h`, `rust-diagnostics.h`, `rust-path.h`, and `rust-system.h`.
- Heavy use of the shared `Builder` and type reconstruction APIs on fields.

## Integration Points
- Reached through `DeriveVisitor::derive` for `BuiltinMacro::Default`.
- Depends on downstream name resolution and type checking to validate that each field type really implements `Default`.

## Risks
- Enum support intentionally lags newer Rust behavior that allows a `#[default]` variant; this file still rejects all enums.
- Like the other derive generators, it does not inspect semantics before creating the impl, so invalid field defaults are caught later.

## Test/Build Signals
- Emits `ErrorCode::E0665` for enums and a direct error for unions.
- `rust_assert(expanded)` in `go` enforces that supported item kinds synthesize an impl.
- Comments document a known language-version mismatch around enum defaults.
