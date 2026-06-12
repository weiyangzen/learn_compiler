# Research: sources/gcc/gcc/rust/expand/rust-derive-eq.h

## Purpose
Declares the builtin `Eq` derive visitor, including the helper APIs that enforce total equality constraints on all nested field types.

## Important APIs/Data Structures
- `class DeriveEq : DeriveVisitor`.
- `go(Item&)`: returns multiple generated items instead of one.
- `assert_receiver_is_total_eq_fn(...)`, `assert_param_is_eq()`, `assert_type_is_eq(...)`: interface for generating proof-like assertions.
- `eq_impls(...)`: packages the generated associated item into two impls.
- `expanded`: vector storage for produced items.

## Control Flow
The header makes the design explicit: gather types from the visited item, build one associated method asserting `Eq` constraints, then return both the primary trait impl and an auxiliary structural marker impl.

## Dependencies
- `rust-derive.h`.
- Uses core AST concepts such as `AssociatedItem`, `Stmt`, `Type`, and `GenericParam` through the shared derive infrastructure.

## Integration Points
- Used by `rust-derive.cc` during builtin derive dispatch.
- Closely related to `rust-derive-partial-eq.*`, which handles runtime equality while this file focuses on total-equality guarantees.

## Risks
- Header comments mention the unresolved `StructuralEq` marker-trait story, signaling design churn in this area.
- Multiple returned items mean callers must preserve ordering and insertion behavior correctly.

## Test/Build Signals
There are no tests here. Expected signals are successful emission of two items and later trait-check diagnostics when nested types do not implement `Eq`.
