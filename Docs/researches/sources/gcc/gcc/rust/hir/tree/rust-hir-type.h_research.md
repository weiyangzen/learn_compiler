# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-type.h

## Purpose
This header defines the concrete non-path HIR type nodes for the GCC Rust frontend, including trait-based opaque types, parenthesized types, tuple and never types, pointer/reference forms, array/slice forms, inferred `_` types, and bare function pointer types.

## Important APIs/Data Structures
`ImplTraitType` and `TraitObjectType` store vectors of polymorphic `TypeParamBound` nodes for `impl Trait` and trait-object syntax.
`ParenthesisedType` wraps a single owned `Type` and overrides `to_trait_bound`.
`TupleType`, `NeverType`, `RawPointerType`, `ReferenceType`, `ArrayType`, `SliceType`, and `InferredType` model the expected Rust type constructors with getters for child types, lifetimes, mutability, and size expressions.
`MaybeNamedParam` stores a function parameter type plus whether the syntax used a name, wildcard, or unnamed form.
`BareFunctionType` stores `for` lifetimes, function qualifiers, ordered parameters, a variadic flag, and an optional return type.

## Control Flow
The header defines the polymorphic surface for each type node: constructors, clone hooks, `to_string`, and visitor dispatch. Composite nodes expose ordered child collections that later traversal code walks deterministically. `has_*` predicates on references, bare functions, and trait-based types guide downstream logic before dereferencing optional state.

## Dependencies
The file includes `rust-hir-type-abstract.h`, `rust-common.h`, `rust-hir-trait-bound.h`, and `rust-hir-item.h`. Through those it depends on shared type/bound abstractions, mutability and identifier types, lifetime parameters, expressions, and function qualifier structures.

## Integration Points
`DefaultHIRVisitor` recursively traverses every child type and bound shape declared here.
`TraitBound` vectors tie these types into generic constraints and trait object semantics.
Function items, type aliases, parameters, and return positions can all reference these nodes through the `Type` base class.
`ParenthesisedType::to_trait_bound` makes this header part of the type-to-bound conversion pipeline.

## Risks
The file mixes pure type representation with several semantic affordances such as `to_trait_bound`, `is_unit_type`, `is_variadic`, and `ParamKind`, so downstream code may implicitly rely on more than syntax.
Many nodes own polymorphic children; correctness depends on deep-copy implementations in the `.cc` file staying aligned with the declarations here.
Comments in the file mark the overall type surface as incomplete, which is a direct signal that additional Rust type forms are still expected.

## Test/Build Signals
There are no local tests. Strong signals come from successful compilation of visitors, type-checking code, and any lowering path that reconstructs these nodes as strings or clones them.
The long list of `accept_vis` methods indicates these types are expected to participate in broad cross-cutting traversals rather than isolated use.
