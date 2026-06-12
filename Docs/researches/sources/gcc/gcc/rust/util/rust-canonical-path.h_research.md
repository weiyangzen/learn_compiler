# Research: sources/gcc/gcc/rust/util/rust-canonical-path.h

## Purpose
This header models canonical Rust paths for the resolver and analysis layers. It stores path segments together with owning `NodeId`s and an associated crate number, allowing later passes to identify items using normalized, comparable paths.

## Important APIs/data structures
- `Resolver::CanonicalPath` stores `std::vector<std::pair<NodeId, std::string>> segs` plus `CrateNum crate_num`.
- Constructors are private; factories include:
  - `new_seg`
  - `trait_impl_projection_seg`
  - `inherent_impl_seg`
  - `get_big_self`
  - `create_empty`
- Main operations:
  - `get()` stringifies as `A::B::C`
  - `append`
  - `iterate` over prefixes
  - `iterate_segs` over single-segment views
  - accessors for size, node id, segment lookup, and crate number.

## Control flow
- `new_seg` and the impl/trait factories validate non-empty names and manufacture normalized one-segment paths.
- `append` either returns the right-hand path directly when the left side is empty or appends all segments into a copied vector.
- `iterate` progressively grows a prefix buffer and calls the callback for `A`, then `A::B`, then `A::B::C`, stopping early if the callback returns false.
- `iterate_segs` instead emits one-segment paths for each segment independently.
- Equality and ordering compare the stringified form, not structural vectors directly.

## Dependencies
- Includes `rust-system.h` and `rust-mapping-common.h`.
- Uses `NodeId` and `CrateNum` definitions from the mapping common header.

## Integration points
- Consumed by resolver code and by `rust-hir-map.h`, which stores canonical paths against `NodeId`s.
- `RustIdent` in `rust-identifier.h` embeds a `CanonicalPath`.
- Module child and item lookup in `Mappings` use canonical paths as stable identifiers.

## Risks
- `get()` reconstructs the full string on every call; equality and ordering therefore allocate and concatenate repeatedly.
- `operator<` sorts by rendered string only, ignoring `crate_num`, which is fine only if path strings are already globally unique in the intended use sites.
- Comments show unresolved questions about exact formatting for impl paths, so canonicalization policy may still be evolving.

## Test/build signals
- No explicit tests are embedded.
- Rich assertion use catches invalid empty segments or unknown crate numbers in debug/checking builds.
