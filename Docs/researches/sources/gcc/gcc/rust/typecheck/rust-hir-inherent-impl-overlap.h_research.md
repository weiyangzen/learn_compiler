# Research: sources/gcc/gcc/rust/typecheck/rust-hir-inherent-impl-overlap.h

## Purpose
This header contains a complete pass that detects overlapping inherent impl items with the same name on compatible self types. Despite being a header, it contains executable pass logic.

## Important APIs/data structures
- `OverlappingImplItemPass::go()` is the top-level entry point.
- `impl_mappings` maps `TyTy::BaseType*` self types to sets of `(HIR::ImplItem*, std::string)` pairs.
- `process_impl_item(...)`, `scan()`, `possible_collision(...)`, and `collision_detected(...)` implement the pipeline.

## Control flow
- `go()` iterates all impl items through `mappings.iterate_impl_items(...)`, skipping trait impls and indexing inherent impl items by resolved self type and item name.
- `scan()` does an O(n^2) comparison across collected self types using `types_compatable(...)`, with an extra equality check when both sides are generic.
- When two compatible impl types expose the same item name, `possible_collision(...)` calls `collision_detected(...)` to emit `E0592`.

## Dependencies
- Depends on `rust-hir-type-check-base.h` and `rust-type-util.h`.
- Relies on `query_type(...)`, `types_compatable(...)`, and GCC diagnostic helpers.

## Integration points
- This is a validation pass over already-resolved impl items, not a type constructor itself.
- It complements method resolution by rejecting duplicate inherent method/associated-item definitions before lookup ambiguity becomes runtime compiler state.

## Risks
- The scan is quadratic and global over inherent impl self types.
- It ignores trait impls entirely, which is intentional here but means overlap policy is split across different mechanisms.
- Generic-type compatibility heuristics are conservative but still hand-rolled.

## Test/build signals
- Main signal is emission of `E0592` for duplicate inherent definitions on compatible self types.
- Rich-location fixit data is included, so diagnostic regression tests should be able to lock behavior down.
