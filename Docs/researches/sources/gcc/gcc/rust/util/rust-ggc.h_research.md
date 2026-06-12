# Research: sources/gcc/gcc/rust/util/rust-ggc.h

## Purpose
This header defines lightweight wrappers around GCC garbage-collected `tree` nodes used by the Rust frontend, mainly for identifiers and chained tree lists.

## Important APIs/data structures
- `class GGC::Ident` wraps a GCC `tree` identifier and exposes:
  - constructors from `const char *`, `std::string`, and `Rust::Identifier`
  - equality with another `Ident` or a `std::string`
  - `c_str()`, `size()`, `empty()`, `as_string()`, `as_tree()`
- `class GGC::ChainList` builds `TREE_CHAIN` linked lists incrementally using:
  - `push_back(tree ent)`
  - `get_head()`
- Move operations are defined for `ChainList`; copy operations are intentionally absent.

## Control flow
- `ChainList` maintains `head` and a pointer to the tail cdr slot, so `push_back` mutates the `TREE_CHAIN` field of the appended node and advances the tail pointer.
- The move constructor/assignment preserve list ownership semantics by transferring `head` and tail state, then resetting the source object.

## Dependencies
- Includes `rust-system.h` and GCC’s `tree.h`.
- Forward-declares `Rust::Identifier`.

## Integration points
- `Ident` is the Rust frontend’s direct bridge into GCC identifiers.
- `ChainList` is a convenience for building backend tree chains without open-coding pointer manipulation at each call site.

## Risks
- `ChainList::push_back` mutates the appended `tree` node’s `TREE_CHAIN`, so a node must not be pushed into multiple lists; the file warns about this explicitly.
- `Ident` exposes raw `tree` via `as_tree()`, so downstream code can bypass the wrapper’s invariants.

## Test/build signals
- No dedicated tests are present.
- The interface is thin over GCC primitives, so most validation comes from backend-integration builds.
