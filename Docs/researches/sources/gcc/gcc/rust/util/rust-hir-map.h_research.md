# Research: sources/gcc/gcc/rust/util/rust-hir-map.h

## Purpose
This header declares the Rust frontend’s main analysis mapping service and the `NodeMapping` value object used to carry synchronized crate/node/HIR/def identifiers.

## Important APIs/data structures
- `NodeMapping` exposes accessors for `CrateNum`, `NodeId`, `HirId`, `LocalDefId`, `DefId`, plus `get_error()` and `as_string()`.
- `Mappings` is a singleton service with APIs for:
  - ID allocation
  - AST/HIR crate insertion and lookup
  - item/type/expr/stmt/pattern/module/impl/trait mapping
  - node/HIR/location/canonical-path conversion
  - macro and procedural macro registration
  - lang-item, visibility, module tree, AST item, auto trait, and capture tracking.
- Internally it owns a large collection of `std::map`, `std::set`, `std::vector`, and `std::unordered_map` registries plus a synthetic `HIR::ImplBlock *builtinMarker`.

## Control flow
- The header defines the public contract for a stateful, insert-then-lookup registry. The paired `.cc` file provides the map population rules and assertion behavior.
- Many inline methods already reveal intended invariants:
  - `insert_impl_item_mapping` and `insert_trait_item_mapping` assert uniqueness.
  - `lookup_associated_impl` and `lookup_trait_item_mapping` assert presence.
  - `insert_canonical_path` tolerates duplicate insertions only if the existing path is equal or longer.

## Dependencies
- Includes `optional.h`, `rust-system.h`, `rust-location.h`, `rust-mapping-common.h`, `rust-canonical-path.h`, forward-declaration headers for AST/HIR, `rust-lang-item.h`, `rust-privacy-common.h`, `libproc_macro_internal/proc_macro.h`, and `rust-proc-macro.h`.

## Integration points
- This header is a major coordination point across frontend phases because it exposes nearly every cross-phase lookup needed after parsing starts.
- It binds together canonical paths, lang items, proc macro metadata, module hierarchy, and AST/HIR identity.

## Risks
- The public surface is very wide, which increases the chance that future changes accidentally break consumers or allow inconsistent partial state.
- The service uses both raw pointers and references returned from internal containers, so ownership and lifetime discipline are assumed rather than encoded.

## Test/build signals
- No tests are embedded in the header.
- Because the class is so central, signature changes here will trigger broad compile fallout, which is useful but also means refactors are expensive.
