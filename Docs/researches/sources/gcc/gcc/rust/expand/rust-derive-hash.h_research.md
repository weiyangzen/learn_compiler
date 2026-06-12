# Research: sources/gcc/gcc/rust/expand/rust-derive-hash.h

## Purpose
Declares the builtin `Hash` derive visitor and its helpers for synthesizing per-field hashing logic.

## Important APIs/Data Structures
- `class DeriveHash : DeriveVisitor`.
- `hash_call`, `hash_fn`, `hash_impl`: layered helpers for expression, method, and impl generation.
- `match_enum_tuple`, `match_enum_struct`: enum-specific arm builders.
- Static identifiers `state`, `state_type`, and `discr`: reserved names used in generated code.
- `expanded`: output impl item holder.

## Control Flow
The declared API implies a clear pipeline: produce hash expressions, group them into a method body, build a trait impl, and branch by item kind using the `visit_*` overrides.

## Dependencies
- `rust-derive.h` for shared visitor and builder machinery.
- Requires AST forms for expressions, associated items, match cases, and generic params.

## Integration Points
- Consumed by builtin derive dispatch in `rust-derive.cc`.
- Sits beside `Eq`, `PartialEq`, and `Ord` derives as another field-structured code generator.

## Risks
- The generated temporary names are embedded as raw strings; hygiene assumptions are implicit rather than enforced in the interface.
- Union rejection depends on the implementation, not the declaration.

## Test/Build Signals
No tests are present in the header. The relevant signals are whether a `Hash` impl is emitted, whether unions trigger diagnostics, and whether later type checking accepts the generated hasher signature.
