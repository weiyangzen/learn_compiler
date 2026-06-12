# Research: sources/gcc/gcc/rust/expand/rust-derive-eq.cc

## Purpose
Implements builtin `#[derive(Eq)]` by generating both an `Eq` impl and a marker-trait impl for structural equality, plus an internal method that forces every contained type to satisfy `Eq`.

## Important APIs/Data Structures
- `get_eq_trait_path(builder)`: canonical `core::cmp::Eq` path helper.
- `assert_receiver_is_total_eq_fn(types)`: builds the trait method that inserts local assertions for all contained field types.
- `assert_param_is_eq()`: synthesizes `struct AssertParamIsEq<T: Eq + ?Sized> { _t: PhantomData<T> }`.
- `assert_type_is_eq(type)`: emits `let _: AssertParamIsEq<type>;`.
- `eq_impls(...)`: returns two items, the `Eq` impl and a marker `StructuralEq` impl.

## Control Flow
Each `visit_*` collects all contained field types by reconstructing them from the AST. Enums flatten all tuple and struct variant payload types. The collected types feed `assert_receiver_is_total_eq_fn`, which creates a block containing the helper struct declaration and one assertion statement per type. `eq_impls` then uses `setup_impl_generics` to add `Eq` bounds to generic parameters for the actual `Eq` impl, while emitting `StructuralEq` without extra bounds.

## Dependencies
- `rust-derive-eq.h`, `rust-ast.h`, `rust-expr.h`, `rust-item.h`, `rust-path.h`, `rust-pattern.h`, `rust-system.h`.
- Lang items: `SIZED`, `PHANTOM_DATA`, and `STRUCTURAL_TEQ`.

## Integration Points
- `rust-derive.cc` calls `DeriveEq::go` and expects two generated items.
- The generated helper method relies on later type checking to reject non-`Eq` field types.

## Risks
- The helper struct is injected into the method body through AST statements; if later stages assume only specific statement forms there, subtle lowering issues could appear.
- Union support is enabled here even though Rust semantics around `Eq` on unions may be contentious; correctness is delegated downstream.
- A local TODO notes the manual type-path construction is awkward.

## Test/Build Signals
- There are no explicit tests in-file.
- Strong signals are the generated `assert_receiver_is_total_eq` method and downstream type errors when any reconstructed type fails the `Eq` bound.
- Lack of `rust_error_at` for unions means semantic validation is expected after expansion, not during it.
