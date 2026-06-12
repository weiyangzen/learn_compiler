# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-function-collector.h

## Purpose
`FunctionCollector` gathers HIR functions and closures that are candidates for borrow checking. It deliberately performs only enough traversal to find top-level bodies, not full nested-body discovery.

## Important APIs/Data Structures
- `go(HIR::Crate&)` starts traversal over crate items.
- `functions` stores `HIR::Function*`; `closures` stores `HIR::ClosureExpr*`.
- `get_functions()` and `get_closures()` expose the collected sets.
- The visitor overrides `visit(HIR::Function&)` and `visit(HIR::ClosureExpr&)`; almost every other visitor is a no-op.

## Control Flow
- The collector visits crate items.
- On a function, it records the function pointer and then descends into the definition body.
- On a closure expression, it records the closure and descends into its body expression.
- Nested closures/functions are called out as a TODO, so traversal is intentionally incomplete.

## Dependencies
- Depends on HIR expression/item/visitor definitions and `rust-system.h`.
- Uses `HIRFullVisitor` as the base.

## Integration Points
- Used by `BorrowChecker::go` to define which bodies are processed.
- The collected closures currently only drive a later “not implemented yet” diagnostic.

## Risks
- The TODO about nested closures/functions means the collector can miss borrow-checkable bodies embedded deeper in already visited bodies.
- Storing raw pointers assumes HIR ownership remains stable for the pass duration.

## Test/Build Signals
- Build-time visitor compatibility is the main static signal.
- Functional coverage comes from borrow-checker tests that depend on all expected functions being discovered.
