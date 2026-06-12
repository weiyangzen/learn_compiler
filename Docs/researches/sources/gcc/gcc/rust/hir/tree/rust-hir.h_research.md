# Research: sources/gcc/gcc/rust/hir/tree/rust-hir.h

## Purpose
This header defines foundational HIR container and base-node interfaces for the Rust frontend. It exposes the abstract surfaces for trait items and impl items, plus the top-level `HIR::Crate` object that owns the HIR item list for one compilation unit.

## Important APIs/data structures
- `HIR::TraitItem` is an abstract base class for trait members. It stores `Analysis::NodeMapping`, exposes `trait_identifier()`, `get_trait_locus()`, `get_item_kind()`, attr accessors, `to_string()`, clone support, and visitor entry through `accept_vis(HIRTraitItemVisitor&)`.
- `HIR::ImplItem` is the analogous abstract base for inherent/trait impl members. It defines `get_impl_mappings()`, `get_locus()`, `get_impl_item_type()`, `get_impl_item_name()`, clone support, and visitor entry for both impl and stmt visitors.
- `HIR::Crate` owns `std::vector<std::unique_ptr<Item>> items`, inner attributes via `WithInnerAttrs`, and a crate-level `Analysis::NodeMapping`.
- `TupleIndex` is aliased at namespace scope and is part of the HIR type vocabulary.

## Control flow
- This file is mostly declarative. Construction paths initialize node mappings and container ownership; runtime behavior is deferred to virtual methods and to definitions in `rust-hir.cc`.
- Clone methods are standardized: public wrappers allocate `std::unique_ptr` around protected pure-virtual `clone_*_impl()` hooks implemented by subclasses.
- Visitor dispatch is staged by exposing `accept_vis` entry points on the abstract bases, allowing downstream passes to traverse heterogeneous trait/impl item collections through virtual dispatch.

## Dependencies
- Pulls in core Rust frontend infrastructure: `rust-system.h`, AST declarations, HIR visitation/attrs/bounds/map headers, token definitions, location handling, and diagnostics.
- Depends on `Item`, `Node`, `WithInnerAttrs`, and visitor classes defined in related HIR headers.
- Uses `Analysis::NodeMapping` to tie HIR nodes back to parser/analysis identity.

## Integration points
- Concrete HIR node subclasses across the Rust frontend inherit from `TraitItem` or `ImplItem` and must implement the clone, visitor, rendering, and identity contracts declared here.
- The crate builder/lowering stage constructs `HIR::Crate` and passes it into later stages such as metadata export, type checking, and borrow analysis.
- Debugging and diagnostics code consume the `to_string()`/`to_debug_string()` interfaces defined here and implemented elsewhere.

## Risks
- This header defines key ownership boundaries. Any subclass that misimplements clone hooks can break copy behavior of containers holding `TraitItem` or `ImplItem`.
- `ImplItem::get_hir_kind()` returns `IMPL`, which is semantically broad; downstream code must not assume that `BaseKind::IMPL` means only an impl block rather than any impl item.
- Because `Crate::get_items()` returns a mutable reference, external passes can mutate the root HIR in-place, so invariants depend on discipline rather than encapsulation.

## Test/build signals
- Being a base header, its primary signal is compile-time: visitor signature mismatches, missing subclass overrides, or incomplete type dependencies would break the build.
- Runtime coverage comes indirectly from every pass that traverses trait items, impl items, or crate items. Failures often surface as bad cloning, wrong visitor dispatch, or malformed crate dumps rather than targeted tests in this file.
