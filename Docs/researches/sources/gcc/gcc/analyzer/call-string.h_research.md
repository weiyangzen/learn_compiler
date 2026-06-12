# Research: sources/gcc/gcc/analyzer/call-string.h

## Purpose
This header declares the analyzer’s persistent call-stack abstraction, used to represent interprocedural context at program points without duplicating full stack state on every edge.

## Important APIs/Data Structures
- `class call_string`
- Nested `struct element_t` describing one call frame.
- Key APIs:
  - `push_call`
  - `get_parent`
  - `calc_recursion_depth`
  - `count_occurrences_of_function`
  - `get_return_node_in_caller`
  - `validate`
  - `print`, `to_json`
- Internal `hashmap_traits_t` supports child interning by pushed frame.

## Control Flow
- Declarative only in this header, except for trivial inline accessors.
- Usage model is functional/persistent: callers ask the manager for a root string, then derive child strings with `push_call`.

## Dependencies
- Forward declarations for `supergraph`, `supernode`, and `call_and_return_op`.
- GCC hash-map and vector utilities.

## Integration Points
- Owned by `region_model_manager` according to the comments.
- Used by program points, custom return edges, and diagnostic stack-depth reporting.

## Risks
- The type is effectively manager-owned and noncopyable, so lifecycle assumptions are central to correct use.
- The hash traits depend primarily on call-superedge identity; collisions are handled, but semantic uniqueness still matters.

## Test/Build Signals
- The explicit `validate` API indicates this structure has dedicated invariant checks in checking builds.
- JSON/debug printing make it easier to confirm interprocedural context during analyzer regressions.
