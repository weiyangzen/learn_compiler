# Research: sources/gcc/gcc/rust/resolve/rust-forever-stack.cc

## Purpose
This file implements `ForeverStackStore`, a namespace-agnostic trie-like storage layer used to keep scope nodes alive after logical pops. It is a lower-level building block for the broader forever-stack design documented in the header.

## Important APIs/Data Structures
- `ForeverStackStore::Node`: stores four per-namespace ribs (`value_rib`, `type_rib`, `label_rib`, `macro_rib`), child links, `NodeId`, and optional parent.
- Node operations: `insert_child(...)`, `get_child(...)`, `get_parent()`, `get_parent_path()`, `get_rib(...)`, `insert(...)`, `insert_shadowable(...)`, `insert_globbed(...)`, `reverse_iter(...)`, `child_iter(...)`, `find_closest_module()`, and `dfs_node(...)`.
- Store operations: `get_root()` and `get_node(NodeId)`.

## Control Flow
Nodes are inserted into a persistent tree keyed by `(NodeId, optional path)` links. Lookup operations either walk parents outward (`reverse_iter`) or recurse through children (`dfs_node`). Name insertion delegates to the correct namespace rib on the current node, while module lookup climbs parents until a module or root boundary is found.

## Dependencies
The implementation depends on `rust-rib.h` for namespace-aware rib storage, diagnostics/assertion helpers, AST identifier and `NodeId` types, and `optional.h`/`expected.h`.

## Integration Points
Although `NameResolutionContext` currently uses the templated `ForeverStack` rather than `ForeverStackStore` directly, this file captures the same persistent-scope idea and shares many helper semantics with the template implementation in `rust-forever-stack.hxx`.

## Risks
The const overload of `find_closest_module()` appears inconsistent with the non-const version: it tests `value_rib.kind != Rib::Kind::Module` where the non-const code tests equality, which is a likely logic bug. The class also keeps all nodes forever, so memory growth is intentional and must be budgeted at compiler scale.

## Test/Build Signals
The file is assertion-heavy and debug-oriented but has no embedded self-tests. It is best read as infrastructure code whose correctness is validated indirectly by resolver integration behavior.
