# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-context.h

## Purpose
Declares `UnusedContext`, the shared analysis-state container for HIR unused checking.

## Important APIs/data structures
- Variable-use API: `add_variable`, `is_variable_used`.
- Assignment API: `add_assign`, `remove_assign`, `is_variable_assigned`.
- Mutability API: `add_mut`, `remove_mut`, `is_mut_used`.
- Label API: `add_label`, `is_label_used`.
- Debug API: `as_string()`.
- Backing containers:
  - `std::unordered_set<HirId> used_vars`
  - `std::unordered_set<HirId> mutable_vars`
  - `std::map<HirId, std::vector<HirId>> assigned_vars`
  - `std::unordered_set<HirId> used_labels`

## Control flow
This is a passive state object. Collectors and checkers update/query it; it performs no traversal or diagnostics on its own.

## Dependencies
- `rust-mapping-common.h` for `HirId`.

## Integration points
- Central contract object between `UnusedCollector` and `UnusedChecker`.
- Could be reused by future HIR lint passes that need lightweight use/assignment facts.

## Risks
- The header does not document the inverted semantics of `mutable_vars` versus `is_mut_used`, which can confuse maintainers.
- No const accessors expose the full assignment stack state, so advanced consumers must work through narrow predicates.

## Test/build signals
- The explicit API split makes it suitable for small direct unit tests independent of full HIR traversal.
