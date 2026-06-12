# Research: sources/gcc/gcc/rust/expand/rust-derive-clone.cc

## Purpose
Implements AST-level expansion for `#[derive(Clone)]` by synthesizing a `Clone` trait impl for structs, tuple structs, enums, and unions.

## Important APIs/data structures
- `DeriveClone::go(Item&)` visits the target item and returns the synthesized impl item.
- `clone_call(std::unique_ptr<Expr>&&)` builds a qualified `Clone::clone(...)` call using the builder.
- `clone_fn(std::unique_ptr<Expr>&&)` constructs the method body for `fn clone(&self) -> Self`.
- `clone_impl(...)` wraps the generated `clone` method into an `impl Clone for <type>` with generic bounds established via `setup_impl_generics`.
- Variant-specific helpers:
  - `visit_tuple`
  - `visit_struct`
  - `clone_enum_identifier`
  - `clone_enum_tuple`
  - `clone_enum_struct`
  - `visit_enum`
  - `visit_union`
- The implementation uses many AST builder helpers to construct paths, patterns, blocks, fields, match arms, and impl items.

## Control flow
- `go` dispatches on the AST item kind through the derive visitor and asserts that `expanded` was produced.
- For tuple structs, `visit_tuple` builds a constructor call where each field is `Clone::clone(&self.<index>)`.
- For normal structs:
  - unit structs clone by constructing the unit value directly;
  - non-unit structs rebuild each field as `field: Clone::clone(&self.field)`.
- For enums, `visit_enum` builds a `match self { ... }`:
  - unit/discriminant variants return themselves unchanged;
  - tuple variants destructure into synthetic local names like `__self_0` and clone each;
  - struct variants destructure by field name and clone each field when rebuilding.
- For unions, `visit_union` generates a special block that enforces `Self: Copy + ?Sized` via a synthesized `AssertParamIsCopy<T>` helper struct, then clones by dereferencing `self`; this avoids field-wise union pattern manipulation.
- All generated bodies are wrapped through `clone_fn` and `clone_impl`.

## Dependencies
- `rust-derive-clone.h` and the underlying derive visitor/builder infrastructure.
- AST/item/expression/path/pattern node constructors.
- `LangItem` support for `CLONE`, `COPY`, `SIZED`, and `PHANTOM_DATA`.
- GCC assertions/utilities through `rust-system.h`.

## Integration points
- Runs during derive expansion, before semantic analysis of the generated impl.
- Depends heavily on a builder/accumulator abstraction shared by derive macros.
- The generated code assumes a `Clone` path is usable even though comments note that full `core` linking is not yet available; this is a temporary compatibility bridge.

## Risks
- Comments indicate current compromises versus rustc, especially around fully qualified `core::clone::Clone::clone` and unsupported struct-pattern renaming forms.
- Union handling is a workaround based on `Copy` assertions rather than true structural cloning.
- The implementation assumes cloned generic parameters can be bounded through `setup_impl_generics`; subtle trait-bound interactions could surface elsewhere.
- `go` asserts `expanded`, so unsupported item kinds would fail hard rather than report a graceful derive error here.

## Test/build signals
- Expansion tests should snapshot generated impls for unit structs, record structs, tuple structs, enums with all variant forms, and unions.
- Comments mention Rust version targeting and future `core` integration; build regressions around `Clone::clone` path resolution are likely to surface here first.
- Union tests should verify the generated `AssertParamIsCopy::<Self>` pattern rather than field-wise cloning.
