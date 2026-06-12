# Research: sources/gcc/gcc/rust/ast/rust-type.h

## Purpose
This header defines the Rust AST nodes that model parsed type syntax before backend lowering. It covers trait bounds, `impl Trait`, trait objects, tuple and pointer/reference/array/slice types, inferred `_` types, function-pointer types, and helper payloads such as optionally named parameters.

## Important APIs/Data Structures
- `TraitBound`, `ImplTraitType`, `TraitObjectType`, `ParenthesisedType`, `TupleType`, `NeverType`, `RawPointerType`, `ReferenceType`, `ArrayType`, `SliceType`, `InferredType`, and `BareFunctionType` are the main node classes.
- Many nodes own children through `std::unique_ptr` and implement deep-copy constructors plus `clone_*`/`reconstruct_impl` hooks to preserve polymorphism.
- `MaybeNamedParam` stores function-pointer parameter metadata, including outer attributes, optional names, and the parameter type.
- Common APIs are `as_string()`, `accept_vis(ASTVisitor&)`, `get_locus()`, `get_type_kind()`, and mutable accessors used later by analysis and lowering passes.

## Control Flow
- There is no executable lowering logic here; control flow is object lifecycle driven.
- Parsers and AST transforms construct these nodes, later passes dispatch through `accept_vis`, and cloning/reconstruction paths create structurally similar nodes while preserving or regenerating node IDs.
- Several types support ad hoc conversions back to trait bounds via `to_trait_bound`, which lets ambiguous parsed forms be reused by later stages.

## Dependencies
- Includes `optional.h`, `rust-ast.h`, `rust-expr.h`, and `rust-path.h`.
- Uses `Analysis::Mappings::get().get_next_node_id()` to assign fresh AST node IDs.
- Depends on shared AST concepts such as `Type`, `TypeNoBounds`, `TypeParamBound`, `Lifetime`, `TypePath`, `AnonConst`, `FunctionQualifiers`, `Attribute`, and `Identifier`.

## Integration Points
- Frontend parsing populates these nodes, type/trait analysis reads them, and later HIR/type-lowering code depends on the exact ownership and accessor layout.
- `accept_vis` hooks connect the file to the AST visitor framework.
- `as_string()` and `get_locus()` support diagnostics and debugging across the Rust frontend.

## Risks
- The file contains many mutable getters marked as “dodgy”, which makes aliasing and invariant preservation a real maintenance risk.
- Several `reconstruct_impl` paths are incomplete or lossy, including comments such as `FIXME: This should be reconstruct_expr()` for array sizes and `FIXME: Should params be reconstruct() as well?` for bare function types.
- Reference/lifetime reconstruction is hand-assembled and fragile.
- The header mixes canonical AST design with parser recovery helpers like `to_trait_bound`, so semantic assumptions can leak across phases.

## Test/Build Signals
- Heavy use of `rust_assert` shows that malformed ownership or null child pointers are expected to fail fast in debug-oriented builds.
- Numerous `TODO`/`FIXME` comments identify incompletely specified areas: lifetime handling, visitor/accessor design, reconstruct behavior, and missing type forms.
- Because this is a header-only type-modeling file, breakage is most likely to surface as compile errors or downstream visitor/assertion failures rather than standalone runtime tests.
