# Research: sources/gcc/gcc/analyzer/call-string.cc

## Purpose
This file implements the analyzer’s call-stack representation used to keep interprocedural paths valid, especially ensuring returns go back to the same callsite that pushed the frame.

## Important APIs/Data Structures
- `call_string::element_t`: one call-stack frame containing:
  - calling `superedge`
  - `call_and_return_op`
  - called `function *`
- `call_string` methods:
  - `push_call`
  - `calc_recursion_depth`
  - `count_occurrences_of_function`
  - `cmp`, `cmp_ptr_ptr`
  - `get_return_node_in_caller`
  - `validate`
  - `recursive_log`
  - `print`, `to_json`
- `m_children`: cached child-call-string map for structural sharing.

## Control Flow
- `push_call` interns child call strings: it checks `m_children` for an existing pushed state and allocates only if needed.
- `calc_recursion_depth` counts repetitions of the top-most callsite element to approximate recursion at the current return site.
- `cmp` performs lexicographic ordering over stack elements for deterministic sorting/logging.
- `validate` enforces invariants in checking builds, including parent/length consistency and caller-callee chaining between adjacent frames.
- `recursive_log` prints the tree of interned call strings, eliding shared prefixes.

## Dependencies
- Analyzer supergraph structures and call/return operations.
- Logging support for recursive tree dumps.
- JSON support for debug serialization.

## Integration Points
- Region-model manager owns and interns `call_string` instances.
- Program points and return events rely on this structure to recover return targets and stack depth.
- Sorting/comparison is used when producing deterministic debug output.

## Risks
- Structural sharing means memory ownership is centralized and recursive deletion must remain correct.
- Equality/hashing intentionally keys on call superedge and callee, so any change in uniqueness assumptions for superedges would matter.
- The custom comparison returns shorter strings after longer-prefix matches in a nonstandard order, so callers must rely on its documented semantics rather than assume conventional ascending stack depth.

## Test/Build Signals
- `validate` is active in `CHECKING_P` builds and is the strongest invariant signal.
- `to_json` and `recursive_log` make debugging call-stack behavior practical.
