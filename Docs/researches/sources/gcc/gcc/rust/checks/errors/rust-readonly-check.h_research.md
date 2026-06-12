# Research: sources/gcc/gcc/rust/checks/errors/rust-readonly-check.h

## Purpose
Declares the `HIR::ReadonlyChecker` pass that detects writes to immutable/read-only storage locations in HIR.

## Important APIs/data structures
- `ReadonlyChecker : public DefaultHIRVisitor` shows this is a selective visitor, not a fully exhaustive one.
- Public API consists of constructor and `go(HIR::Crate&)`.
- `enum class lvalue_use` anticipates different write categories (`assign`, `increment`, `decrement`), though the current implementation only uses assignment logic.
- Stored references: `Resolver::Resolver`, `Analysis::Mappings`, `Resolver::TypeCheckContext`, and `StackedContexts<HirId> mutable_context`.
- Private helpers `collect_assignment*`, `check_variable`, and `is_mutable_type` define the pass’s stateful logic around initialization and reassignment.

## Control flow
The interface implies:
- crate-wide traversal via `go`;
- targeted overrides for assignment, path expressions, projections, let-statements, literals, and dereferences;
- mutable-context push/pop around lvalue checking;
- side-table lookups for resolution and type-based mutability.

## Dependencies
- HIR visitor base.
- resolver and type-check interfaces.
- stacked-context helper for nested assignment state.

## Integration points
- Intended to run after resolution and typing, because both are embedded as member references.
- Its focused override list means unlisted HIR nodes rely on inherited default traversal behavior.

## Risks
- The presence of `lvalue_use` without corresponding interface methods indicates incomplete expansion.
- Because the checker is not a full visitor, correctness depends on the default visitor still reaching all relevant write-shaped subexpressions.

## Test/build signals
- Header-level signals point to tests around assignment traversal, let-binding initialization bookkeeping, and mutability derived both from bindings and reference/pointer types.
