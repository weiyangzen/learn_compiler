# Research: sources/gcc/gcc/diagnostics/state-graphs.h

## Purpose
This header defines the diagnostics-facing extension point for "state graphs": directed graphs used to represent program memory/state, primarily for analyzer diagnostics. It does not implement graph construction itself; instead, it documents the conceptual layering over `diagnostics::digraphs` and exposes the conversion hook for GraphViz rendering.

## Important APIs/data structures
- `diagnostics::digraphs::digraph`: not defined here, but this is the foundational graph type that state-graph support extends via node property bags.
- `namespace diagnostics::state_graphs`: namespace wrapper for state-graph-specific functionality.
- `make_dot_graph(const diagnostics::digraphs::digraph &, const logical_locations::manager &)`: exported factory declaration that converts a state graph into a `dot::graph`.
- Forward declaration `namespace dot { class graph; }`: keeps the header lightweight and avoids pulling GraphViz implementation details into all includers.

## Control flow
1. Callers construct or obtain a `diagnostics::digraphs::digraph` whose nodes encode memory-region semantics through attached properties.
2. When a visual form is needed, callers invoke `diagnostics::state_graphs::make_dot_graph`.
3. The implementation in `state-graphs-to-dot.cc` performs the actual traversal and dot-graph construction.
4. Consumers of the returned `dot::graph` can then serialize or further process the visualization through the GraphViz support layer.

## Dependencies
- Includes `diagnostics/digraphs.h`, making the generic digraph API the only mandatory compile-time dependency for users of this header.
- References `logical_locations::manager` and `dot::graph` by name; these are satisfied by the surrounding diagnostics/graphviz infrastructure at implementation sites.

## Integration points
- Serves as the contract between state-graph producers, such as analyzer components attaching memory-state properties to digraph nodes, and visualization code that wants dot output.
- Keeps graph semantics extensible by relying on node property bags rather than defining a separate rigid node class in the header.
- Allows clients to depend on state-graph rendering without including the full implementation file or GraphViz internals.

## Risks
- The interface is intentionally minimal, so semantic requirements are implicit rather than enforced here. Callers can pass a generic digraph that is structurally valid but semantically incomplete for the renderer.
- Because the header only declares the rendering hook, schema drift between state-graph producers and `state-graphs-to-dot.cc` is not caught at the type level.
- The forward-declaration style keeps compile-time coupling low, but it also hides expectations about required property names and logical-location availability from header readers.

## Test/build signals
- This header contains no tests, inline validation, or templates.
- Build signal is mainly linkage correctness: any user of `make_dot_graph` requires the corresponding implementation object file from `state-graphs-to-dot.cc`.
- The surrounding comment block is the main specification artifact, describing that nodes represent memory regions and carry extra properties such as stack-vs-heap classification.
