# Research: sources/gcc/gcc/rust/expand/rust-derive.cc

## Purpose
Acts as the builtin derive dispatcher. It validates derive targets, selects the right derive visitor for each builtin trait, and centralizes generic-impl setup shared by all derive implementations.

## Important APIs/Data Structures
- `DeriveVisitor::derive(Item&, const Attribute&, BuiltinMacro)`: single dispatch entry point for builtin derives.
- `DeriveVisitor::setup_impl_generics(...)`: shared generic/`Self` type builder for generated impls.
- `ImplGenerics`: bundle of `self_type` and impl generic parameters.
- Uses `BuiltinMacro` variants such as `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`, `Hash`, `Ord`, and `PartialOrd`.

## Control Flow
`derive` checks that the annotated item is an enum, struct, or union, then switches on the builtin derive kind and forwards to the specialized visitor. Some derives return one item, others return vectors. Unsupported builtins (`RustcEncodable`, `RustcDecodable`) report `rust_sorry_at`. `setup_impl_generics` clones lifetime/type/const generics, optionally injects an extra trait bound into each type parameter, and constructs the concrete `Self` type path for the impl target.

## Dependencies
- Pulls in all derive visitor headers plus `rust-system.h`.
- Uses AST builder support inherited by `DeriveVisitor` and `BuiltinMacro` names from the macro subsystem.

## Integration Points
- Called from `ExpandVisitor` when handling builtin `#[derive(...)]` attributes.
- Supplies the generic scaffolding consumed by nearly every derive implementation in this subset.

## Risks
- The dispatcher hard-codes builtin coverage; adding a new derive requires edits here and in the builtin-macro registry.
- `Debug` emits only a warning and still produces a stub impl, which can mask semantic incompleteness.
- If a specialized visitor fails to populate its result after emitting an error, callers can hit internal assertions.

## Test/Build Signals
- Emits a hard error when derive is applied to non-aggregate items.
- Emits a warning for incomplete `derive(Debug)` support.
- Emits `rust_sorry_at` for unimplemented derives.
- `setup_impl_generics` is a key build signal because broken generic reconstruction would affect many derives at once.
