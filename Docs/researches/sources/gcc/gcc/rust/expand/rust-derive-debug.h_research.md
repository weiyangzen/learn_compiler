# Research: sources/gcc/gcc/rust/expand/rust-derive-debug.h

## Purpose
Declares the stub `Debug` derive visitor and makes the incompleteness of the implementation explicit in comments.

## Important APIs/Data Structures
- `class DeriveDebug : DeriveVisitor`.
- `go(Item&)`: returns one generated impl item.
- `stub_debug_fn()`: declared as the placeholder formatter body builder.
- `stub_derive_impl(...)`: declared as the trait-impl constructor.
- `expanded`: stored result.

## Control Flow
The header shows a simple two-level design: per-item `visit_*` methods choose the type name and generics, then `stub_derive_impl` builds the impl using the shared stub formatter method.

## Dependencies
- `rust-derive.h` for visitor/base builder support.
- `rust-ast.h` because the implementation manipulates concrete AST node types.

## Integration Points
- Selected by builtin derive dispatch in `rust-derive.cc`.
- Participates in the same AST insertion pipeline as other derive visitors.

## Risks
- The header comment already flags a semantic gap: the generated impl does not perform debug formatting.
- Union support is declared but, per the paired implementation, expected to reject rather than generate code.

## Test/Build Signals
No tests are declared here. Expected signals are a warning at dispatch time, successful construction of a trait impl for non-unions, and an error for unsupported unions.
