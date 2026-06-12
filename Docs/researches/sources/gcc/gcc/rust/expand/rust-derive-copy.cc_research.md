# Research: sources/gcc/gcc/rust/expand/rust-derive-copy.cc

## Purpose
Implements builtin `#[derive(Copy)]` expansion by generating a marker-trait impl with the right generic bounds.

## Important APIs/Data Structures
- `DeriveCopy::go(Item&)`: drives visitor dispatch and returns the generated item.
- `copy_impl(name, type_generics)`: constructs `impl Copy for <type> {}`.
- `expanded`: temporary storage for the synthesized impl.
- `builder.type_path(LangItem::Kind::COPY)`: resolves the `Copy` trait path through lang items.

## Control Flow
`go` visits the incoming item, one of the four `visit_*` overrides extracts the item name and generics, and `copy_impl` builds the impl. `copy_impl` calls `setup_impl_generics` with an extra `Copy` bound so every type parameter becomes `T: Copy`, then emits a trait impl with no associated items because `Copy` is a marker trait.

## Dependencies
- `rust-derive-copy.h` for the class declaration.
- `rust-hir-map.h` and `rust-path.h`; the implementation directly uses `LangItem::Kind::COPY`.
- Shared derive infrastructure from `DeriveVisitor`.

## Integration Points
- Invoked only through `DeriveVisitor::derive` when `BuiltinMacro::Copy` is selected.
- The generated impl is inserted before the original item by `ExpandVisitor`'s derive handling.

## Risks
- The code does not perform Rust semantic checks itself; it blindly builds a `Copy` impl. Invalid field types are expected to be rejected later by trait resolution/type checking.
- Union handling is allowed here, so semantic rejection, if any, must happen in later compiler stages.

## Test/Build Signals
No file-local tests exist. Main signals are:
- successful generation of one impl item,
- later trait-bound failures if fields or generics are not `Copy`,
- `rust_assert(expanded)` guarding visitor coverage.
