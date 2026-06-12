# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-context.cc

## Purpose
Implements the mutable state container used by HIR unused-analysis passes to remember used variables, pending assignments, mutable-binding usage, and used labels.

## Important APIs/data structures
- `used_vars`, `mutable_vars`, `assigned_vars`, and `used_labels` are the four backing containers.
- `add_variable` / `is_variable_used`.
- `add_assign` / `remove_assign` / `is_variable_assigned`.
- `add_mut` / `remove_mut` / `is_mut_used`.
- `add_label` / `is_label_used`.
- `as_string()` prints a simple textual dump of `used_vars`.

## Control flow
This file only mutates containers:
- uses and labels are set insertion/lookups;
- assignments are a map from definition id to a vector of assignment-instance ids, allowing one-use-at-a-time popping via `remove_assign`;
- mutability usage is inverted: `add_mut` records candidates for “unused mut”, while `remove_mut` clears them when actual mutable use is seen; `is_mut_used` returns true when the id is no longer present.

## Dependencies
- `rust-unused-context.h`.
- Standard containers and stringstream functionality through transitive includes.

## Integration points
- Shared by `UnusedCollector` and `UnusedChecker`.
- Encodes the contract between collection and warning emission, especially for assignment and `mut` usage.

## Risks
- `remove_assign` pops from the vector but never erases an empty map entry.
- `is_variable_assigned` copies the vector (`auto assigned_vec = assigned_vars[id_def]`) instead of referencing it, which is correct but inefficient and inserts empty map entries on misses.
- `is_mut_used` has a counterintuitive name relative to implementation: it returns true when the id is absent from `mutable_vars`.
- `as_string()` only prints used vars, not other tracked states, so it is limited for debugging.

## Test/build signals
- The behavioral contract around `remove_assign` and `is_mut_used` deserves direct tests because it is easy to misread.
- Assignment-stack behavior should be tested with multiple writes to the same binding.
