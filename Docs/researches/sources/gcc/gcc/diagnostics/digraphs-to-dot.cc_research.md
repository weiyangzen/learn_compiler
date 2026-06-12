# Research: sources/gcc/gcc/diagnostics/digraphs-to-dot.cc

## Purpose
Implements the generic translation from diagnostics digraph objects into a Graphviz dot AST, with optional subclass customization for specialized graph kinds.

## Important APIs/Data Structures
Core methods belong to `digraphs::to_dot::converter`: `make_dot_graph_from_diagnostic_graph`, `make_dot_node_from_digraph_node`, `make_dot_edge_from_digraph_edge`, `get_dot_id_for_node`, `get_node_id_for_node`, `has_edges_p`, and virtual attribute hooks for subgraphs, nodes, and edges.

## Control Flow
Conversion first records which nodes participate in edges. Nodes with edges become real dot nodes; nodes without edges are emitted as `subgraph cluster_*` containers holding child nodes recursively. Edge conversion maps source/target nodes into dot node IDs and then lets subclasses decorate the edge. `converter::make` chooses a specialized subclass when `graph_kind == "cfg"`, otherwise it returns the plain converter.

## Dependencies
Uses Graphviz AST classes, XML support headers, diagnostics digraph definitions, SARIF sink helpers, and standard containers.

## Integration Points
Called by `digraph::make_dot_graph` in `digraphs.cc`. Specialized converters such as the CFG implementation plug into the factory method without changing digraph core code.

## Risks
The “either edges or children, not both” comment documents a current simplification that may not represent all graph structures naturally. ID generation also depends on consistent node identity and on the cluster-prefix convention for subgraphs.

## Test/Build Signals
No file-local tests, but the generic dot output is exercised by `digraphs.cc` selftests, which compare printed dot text for simple graphs.
