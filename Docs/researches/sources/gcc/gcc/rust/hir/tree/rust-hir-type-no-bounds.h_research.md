# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-type-no-bounds.h

## Purpose
This header defines `TypeNoBounds`, an intermediate abstract base for type forms that fit Rust's "type without bounds" grammar category.

## Important APIs/Data Structures
`TypeNoBounds` derives from `Type` and adds `clone_type_no_bounds`, plus the pure virtual `clone_type_no_bounds_impl`.
It overrides `clone_type_impl` to delegate directly to `clone_type_no_bounds_impl`, avoiding duplicate clone implementations in derived classes.

## Control Flow
Runtime flow is entirely about cloning polymorphic nodes. A `TypeNoBounds` subclass only needs to implement the narrower clone hook, and callers can still clone it through either `Type` or `TypeNoBounds` interfaces.

## Dependencies
The file depends only on `rust-hir-type-abstract.h`.

## Integration Points
Most concrete type classes in `rust-hir-type.h` and some path forms in `rust-hir-path.h` derive from `TypeNoBounds`.
This layer encodes a grammar distinction used during lowering and lets consumers talk about "non-bound" types without losing generic type polymorphism.

## Risks
The hierarchy optimization is convenient but subtle: derived classes often override both `clone_type_impl` and `clone_type_no_bounds_impl`, and inconsistencies between the two would be hard to spot.
Because the class adds no new data, its value is structural; if later grammar distinctions shift, this intermediate node could become either overused or insufficient.

## Test/Build Signals
There are no file-local tests. Correctness is validated transitively by successful cloning of all derived no-bounds types and by compilation of code that expects the narrower inheritance split.
