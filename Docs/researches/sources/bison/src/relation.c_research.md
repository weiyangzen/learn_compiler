# Research: sources/bison/src/relation.c

Purpose
- Provides low-level utilities for sparse directed relations represented as adjacency lists, including debug printing, transitive propagation over strongly connected components, and destructive transposition.

Important APIs/Data Structures
- `relation` is an array of adjacency lists terminated by `END_NODE`.
- `relation_print` formats a relation with either numeric nodes or a caller-supplied pretty-printer.
- `relation_digraph` computes transitive propagation of `bitsetv function` values along the relation.
- `relation_transpose` replaces a relation with its reverse-edge form.

Control Flow
- `relation_digraph` seeds file-global traversal state and runs `traverse` from each unvisited node with outgoing edges.
- `traverse` performs depth-first search, maintains Tarjan-style stack/index state, unions descendant function bitsets upward, and copies the SCC closure to peers when a component root is found.
- `relation_transpose` counts incoming edges per node, allocates exact-size reversed adjacency arrays, stores reversed edges, frees the original relation, and returns the new one through `R_arg`.

Dependencies
- Uses `bitsetv` and `bitset_or`/`bitset_copy` for closure propagation.
- Uses allocation helpers and tracing flags from `system.h` and `getargs.h`.

Integration Points
- Suitable for grammar graph analyses that need closure or predecessor relations without committing to a heavier graph abstraction.
- The tracing hooks print before and after transpose when `trace_sets` is enabled, making it a shared diagnostic utility.

Risks
- `relation_digraph` relies on file-global scratch state, so it is not reentrant or thread-safe.
- `relation_transpose` is destructive and frees the old adjacency lists, so callers must not retain pointers into the original structure.

Test/Build Signals
- Build is straightforward C plus `bitsetv`.
- Behavior is easiest to validate with deterministic graph fixtures that exercise SCC propagation and transpose round-trips, with optional trace output under `trace_sets`.
