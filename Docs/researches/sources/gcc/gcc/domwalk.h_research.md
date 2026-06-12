# Research: sources/gcc/gcc/domwalk.h

## Purpose
`domwalk.h` declares the generic dominator-tree walker interface. It is the extension point used by GCC passes that want to traverse dominator or post-dominator trees while optionally tracking executable reachability.

## Important APIs/Data Structures
- `class dom_walker` is the central abstraction.
- `enum reachability` defines traversal modes: `ALL_BLOCKS`, `REACHABLE_BLOCKS`, and `REACHABLE_BLOCKS_PRESERVING_FLAGS`.
- Public APIs are the constructor, destructor, and `walk`.
- Subclass hooks are `before_dom_children` and `after_dom_children`.
- `static const edge STOP` is the special callback return value that halts descent below the current dominance node.
- Internal state includes direction, reachability mode, optional RPO mapping, and `m_unreachable_dom`.

## Control Flow
- The header defines the callback contract rather than executing traversal itself.
- `before_dom_children` runs before dominated descendants and may return a taken edge, `NULL`, or `STOP`.
- `after_dom_children` runs after all chosen descendants are processed.
- The constructor optionally accepts a precomputed basic-block-to-RPO mapping; passing `(int *)(uintptr_t)-1` is documented as disabling RPO child ordering entirely.

## Dependencies
- Depends on dominance direction types and CFG types such as `basic_block` and `edge`.
- Exposes `FILE *` and dump-flag-related private helpers indirectly through the class definition in the implementation.

## Integration Points
- Meant to be subclassed by optimization and analysis passes, not used directly as-is.
- The reachability modes make the same walker usable for purely structural dominance traversals and for dataflow-style passes that refine executable edges during the walk.
- `set_all_edges_as_executable` is exported so callers or other infrastructure can seed reachability flags consistently.

## Risks
- The callback contract is subtle: returning a specific edge mutates global edge flags, while `STOP` prunes traversal without equivalent propagation.
- Passing a custom RPO map transfers ordering responsibility to the caller; stale mappings can produce non-deterministic child order relative to CFG shape changes.

## Test/Build Signals
- No tests live in the header.
- Interface drift with CFG or dominance types will be caught at compile time because subclasses and the implementation depend directly on these declarations.
