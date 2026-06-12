# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-bound-abstract.h

## Purpose
Declares the abstract HIR base class for type-parameter bounds. It provides the common polymorphic interface implemented by lifetime bounds and trait bounds.

## Important APIs/Data Structures
- `class TypeParamBound : public FullVisitable`
- `enum BoundType { LIFETIME, TRAITBOUND }`
- Public virtual interface:
  - `std::unique_ptr<TypeParamBound> clone_type_param_bound() const`
  - `virtual std::string to_string() const = 0`
  - `virtual Analysis::NodeMapping get_mappings() const = 0`
  - `virtual location_t get_locus() const = 0`
  - `virtual BoundType get_bound_type() const = 0`
- Protected pure virtual clone hook:
  - `virtual TypeParamBound* clone_type_param_bound_impl() const = 0`

## Control Flow
- Concrete subclasses implement the pure virtual methods and the protected clone hook.
- Callers use `clone_type_param_bound()` for ownership-safe polymorphic copying without knowing the concrete subclass.
- As a `FullVisitable`, the class participates in full HIR traversal and dumping through `accept_vis` inherited/implemented by subclasses.

## Dependencies
- Includes `rust-hir-visitable.h` for visitor interfaces, `rust-system.h` for core frontend types like `location_t`, and `rust-hir-map.h` for `Analysis::NodeMapping`.

## Integration Points
- Used by HIR type nodes that own bounds, such as trait objects, impl traits, type parameters, and where-clause items.
- Lowering code in `rust-ast-lower-type.cc` constructs concrete subclasses behind this interface and stores them in `std::unique_ptr<TypeParamBound>`.
- The dumper and later analyses can query mappings, locus, and bound category uniformly through this base type.

## Risks
- `get_mappings()` returns by value, which copies mapping objects and may be more expensive than reference-returning APIs elsewhere in the HIR.
- The clone contract is manual; forgetting to implement the protected clone hook in a new subclass breaks polymorphic copying semantics.
- The base class distinguishes only lifetime vs trait bound, so additional bound categories would require enum and visitor surface changes.

## Test/Build Signals
- Build-time signal is strong because subclasses must satisfy all pure virtual methods.
- Runtime validation should cover cloning and visitation through base pointers, since many containers store bounds polymorphically.
- Because mappings and loci are part of the abstract interface, tests for later phases can confirm bound nodes preserve source identity after lowering and cloning.
