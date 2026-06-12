# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-bound.h

## Purpose
Defines the concrete HIR representation for lifetime bounds. In this frontend, a `Lifetime` is both a first-class HIR node and a `TypeParamBound` implementation.

## Important APIs/Data Structures
- `class Lifetime : public TypeParamBound`
- Stored state:
  - `AST::Lifetime::LifetimeType lifetime_type`
  - `std::string lifetime_name`
  - `location_t locus`
  - `Analysis::NodeMapping mappings`
- Key methods:
  - constructor taking mapping, lifetime type, name, and locus
  - `std::string to_string() const override`
  - `void accept_vis(HIRFullVisitor&) override`
  - `const std::string& get_name() const`
  - `AST::Lifetime::LifetimeType get_lifetime_type() const`
  - `location_t get_locus() const`
  - `Analysis::NodeMapping get_mappings() const`
  - `BoundType get_bound_type() const`
- Clone support is implemented covariantly through `clone_type_param_bound_impl()`.

## Control Flow
- Instances are value-like HIR objects created during lowering and passed into other nodes, often by copy.
- Visitor dispatch goes through `accept_vis(HIRFullVisitor&)`, allowing dump and analysis passes to treat lifetimes as concrete nodes.
- Cloning through the `TypeParamBound` interface returns a copied `Lifetime`, preserving the value semantics used in many HIR containers.

## Dependencies
- Includes the abstract bound interface from `rust-hir-bound-abstract.h`.
- Includes `rust-common.h` and `rust-hir-path.h`; the latter is not directly used in the visible class body but keeps this header aligned with related bound/path types.

## Integration Points
- Lowered in `rust-ast-lower-type.cc` from AST lifetime syntax and from lifetime bounds inside generic parameters and where clauses.
- Reused in other HIR structures such as loop labels, reference types, and lifetime where-clause items.
- The dumper consumes `to_string()`, visitor dispatch, and mapping/locus access when serializing lifetime-bearing nodes.

## Risks
- `get_mappings()` returns by value instead of reference, unlike many expression/tree APIs; inconsistent access patterns can encourage accidental copies.
- The same concrete class serves both standalone lifetime syntax and bound semantics, which is convenient but can blur conceptual distinctions in later analyses.
- The header exposes no explicit error-state predicate despite a comment mentioning one; any such state must be inferred from `lifetime_type` or naming conventions.

## Test/Build Signals
- Useful tests should cover visitor dispatch, `to_string()` formatting, and cloning through `TypeParamBound`.
- Since lifetimes appear in many lowered constructs, build and integration breakage here tends to fan out broadly through the frontend.
- Preservation of `NodeMapping` and `location_t` is a key signal for later diagnostics and should be validated indirectly through dumping or analysis passes.
