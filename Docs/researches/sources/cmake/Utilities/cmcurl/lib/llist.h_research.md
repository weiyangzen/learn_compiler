# Research: sources/cmake/Utilities/cmcurl/lib/llist.h

## Purpose
`llist.h` declares curl's intrusive doubly linked list types and operations. It is the contract that `llist.c` implements and that other internal modules consume.

## Important APIs and Data Structures
- `Curl_llist_dtor` is the optional payload destructor callback used during removal/destruction.
- `struct Curl_llist` holds head, tail, destructor, size, and debug initialization state.
- `struct Curl_llist_node` holds owner list pointer, payload pointer, prev/next links, and debug initialization state.
- Public operations include initialization, insertion, append, remove, destroy, head lookup, count lookup, payload lookup, node detachment, next-node traversal, and owner-list lookup.

## Control Flow
- There is no executable control flow in the header.
- The header shapes how callers must interact with the list: members are intentionally documented as non-public and consumers are expected to use the accessor/manipulation functions instead of touching fields directly.

## Dependencies
- The header includes `curl_setup.h` for types such as `size_t` and debug configuration.

## Integration Points
- Any internal module can embed `struct Curl_llist_node` inside its own records and manage them with these APIs.
- `Curl_node_take_elem()` provides a deliberate escape hatch for modules that want list unlinking without destructor side effects.

## Risks
- The structs are visible, so callers technically can bypass the API and corrupt list invariants despite the warning comment.
- Because node ownership is external, lifetime mistakes in consuming modules are not prevented at the type level.

## Test/Build Signals
- The header exposes the same functions that `llist.c` marks with `@unittest 1300`.
- `DEBUGBUILD` adds `_init` members to both structs, so ABI/layout differs between debug and non-debug builds by design.
