# Research: sources/gcc/gcc/rust/expand/rust-derive-copy.h

## Purpose
Declares the `DeriveCopy` visitor responsible for generating builtin `Copy` trait impls.

## Important APIs/Data Structures
- `class DeriveCopy : DeriveVisitor`: specialization over item kinds eligible for derive expansion.
- `go(Item&)`: public derivation entry point.
- `copy_impl(...)`: private helper that creates the marker-trait impl for a named type with generics.
- `expanded`: result holder.
- `visit_struct`, `visit_tuple`, `visit_enum`, `visit_union`: shape-specific hooks.

## Control Flow
The declared flow mirrors the other derive visitors: `go` dispatches into one overridden visitor method, that method extracts the item name/generics, and `copy_impl` returns the final impl item stored in `expanded`.

## Dependencies
- `rust-derive.h` for the base visitor and builder support.
- `rust-ast-builder.h` because the implementation constructs AST nodes directly.

## Integration Points
- Selected by `DeriveVisitor::derive` for `BuiltinMacro::Copy`.
- Shares generic-bound setup and AST builder utilities with the rest of the derive subsystem.

## Risks
- The interface alone shows no pre-validation of field contents or unsafe forms; that means correctness depends on later compiler stages and on the implementation in the paired `.cc`.

## Test/Build Signals
This header exposes no tests. Build-time signals come from whether `go` returns a non-null generated item and whether the resulting impl passes later type checking.
