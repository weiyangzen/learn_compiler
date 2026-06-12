# Research: sources/gcc/gcc/rust/expand/rust-derive-default.h

## Purpose
Declares the builtin `Default` derive visitor and its helper interface for building `default()` implementations.

## Important APIs/Data Structures
- `class DeriveDefault : DeriveVisitor`.
- `default_call(...)`: helper for trait-qualified `Default::default` calls.
- `default_fn(...)`: builds the associated method body.
- `default_impl(...)`: builds the enclosing trait impl.
- `expanded`: stores the generated impl item.

## Control Flow
The header lays out a three-stage pipeline: create per-field/per-type default expressions, wrap them in a `default()` associated function, then emit the final trait impl selected by the `visit_*` override.

## Dependencies
- `rust-derive.h` and `rust-ast.h`.
- Implicitly depends on field type reconstruction and the builder utilities exposed by the derive base.

## Integration Points
- Chosen in `rust-derive.cc` for builtin `Default`.
- The helper signatures align with the implementation in the paired `.cc`, which is inserted into the AST by the macro expansion visitor.

## Risks
- The header comment still mentions debug formatting, which appears to be copied from `DeriveDebug`; that stale comment is a maintenance hazard.
- There is no indication here of the enum limitation, so callers must rely on implementation-time diagnostics.

## Test/Build Signals
No direct tests are visible. Build behavior should be driven by generated impl shape, plus diagnostics from unsupported item forms and later trait-bound checking.
