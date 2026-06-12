# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-type-abstract.h

## Purpose
This header defines the abstract HIR type base class. It is the common polymorphic root for all Rust types represented in HIR, from paths and tuples to trait objects and function pointers.

## Important APIs/Data Structures
`Type` derives from `Node` and `FullVisitable`, fixes `BaseKind` to `TYPE`, and exposes `clone_type`, `to_string`, `to_debug_string`, `to_trait_bound`, `accept_vis(HIRTypeVisitor&)`, `get_mappings`, and `get_locus`.
The class stores shared `Analysis::NodeMapping` and `location_t` fields used by all concrete type nodes.
`to_trait_bound` is the notable special hook: it allows selected type shapes to be reinterpreted as trait bounds without pushing that logic into every caller.

## Control Flow
The file defines the abstract control surface for types. Consumers operate through base pointers for cloning, rendering, visitor dispatch, and optional type-to-bound conversion. `clone_type` wraps the raw `clone_type_impl` result in `unique_ptr`, and subclasses override `accept_vis` for type-specific traversal.

## Dependencies
The header depends on `rust-hir-node.h`, `rust-hir-visitable.h`, `rust-system.h`, and `rust-hir-map.h`. It forward-declares `TraitBound` to avoid a heavier include while still exposing `to_trait_bound`.

## Integration Points
All concrete type files in this subset build on this base, including `TypeNoBounds`, path types, trait-object types, and function pointer types.
Visitor infrastructure in `rust-hir-visitor.h` relies on each subclass satisfying the `accept_vis` contract declared here.
Diagnostic rendering and debug dumps use `to_string` and `to_debug_string` through this abstraction.

## Risks
The base class mixes two roles: generic type polymorphism and the specialized `to_trait_bound` conversion hook. That keeps callers simple but introduces a semantic capability that only some subclasses actually support.
Subclasses must keep `mappings` and `locus` coherent with the base fields; failures would break debug output and source-location-based diagnostics.

## Test/Build Signals
This header has no direct tests. Build signals come from successful subclass compilation and any pass that clones or visits heterogeneous `Type` pointers.
The explicit `to_trait_bound` hook suggests downstream semantic code depends on precise override behavior rather than external pattern matching alone.
