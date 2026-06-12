# Research: sources/gcc/gcc/domwalk.cc

## Purpose
`domwalk.cc` implements a generic dominator-tree walker used by GCC analyses and transformations that need structured pre-order and post-order visitation over dominance or post-dominance trees, with optional executable-edge reachability tracking.

## Important APIs/Data Structures
- `dom_walker` constructor, destructor, and `walk` method provide the traversal engine.
- Reachability support is implemented through `bb_reachable`, `propagate_unreachable_to_edges`, and the external helper `set_all_edges_as_executable`.
- Internal ordering helper `sort_bbs_postorder` arranges dominance children using reverse-postorder information when requested.
- The class-level sentinel `dom_walker::STOP` tells the walker to stop descending below a block.

## Control Flow
- `walk` performs an explicit-stack traversal rather than recursion. It lazily computes a basic-block index to RPO map when needed for dominator walks.
- If reachability mode is `REACHABLE_BLOCKS`, the walk begins by marking all edges executable.
- For each block, the walker first decides whether the block is reachable via `bb_reachable`.
- Reachable blocks invoke the subclass hook `before_dom_children`; if that returns a specific taken edge, competing outgoing edges are marked non-executable. If it returns `STOP`, children are not traversed.
- Unreachable blocks skip the callback and instead call `propagate_unreachable_to_edges`, which clears executable flags on outgoing edges and some dominated backedges.
- After children are processed, reachable blocks invoke `after_dom_children`; unreachable blocks can clear the `m_unreachable_dom` sentinel when the walk exits the unreachable region.

## Dependencies
- Depends on CFG analysis utilities from `cfganal.h` and on dominance queries such as `dominated_by_p`, `first_dom_son`, and `next_dom_son`.
- Uses dump infrastructure from `dumpfile.h` for optional detail logging.
- Uses GCC allocation helpers and edge flags such as `EDGE_EXECUTABLE`.

## Integration Points
- Designed for subclassing: passes override `before_dom_children` and/or `after_dom_children` to perform block-local work during traversal.
- Supports both full-CFG walks and reduced reachable-only walks, which is useful for sparse conditional reasoning and propagation passes.
- Consumes existing dominance information rather than computing it, so it is downstream infrastructure for analyses that already trust `dominance.cc`.

## Risks
- Reachability reasoning is intentionally conservative and tied to `EDGE_EXECUTABLE` side effects; passes using the preserving mode must understand prior edge-flag state.
- Ordering only uses RPO when walking dominators, not post-dominators.
- `STOP` prunes descendants semantically but the file notes the walk still does linear work in function size, which can surprise callers expecting region-bounded cost.

## Test/Build Signals
- No dedicated selftests are present in this file.
- Build-time signal is moderate: the file depends on dominance and CFG interfaces that will fail loudly if their contracts change.
- Optional dump logging provides runtime observability for reachability decisions during pass debugging.
