# Research: sources/gcc/gcc/diagnostics/state-graphs-to-dot.cc

## Purpose
This file converts a diagnostics state graph into a GraphViz `.dot` graph. The specific target is analyzer-style memory/state visualization: input nodes describe memory regions and subregions, while output nodes become nested GraphViz subgraphs or plaintext-table nodes with ports so inter-node edges can be drawn cleanly.

## Important APIs/data structures
- `state_graphs::make_dot_graph`: exported factory returning `std::unique_ptr<dot::graph>`. This is the only public symbol in the file and the implementation behind the declaration in `state-graphs.h`.
- `state_diagram : public dot::graph`: the main builder object. Its constructor consumes a `diagnostics::digraphs::digraph` plus `logical_locations::manager` and emits dot statements immediately.
- `get_depth`: recursively computes maximum descendant depth for a digraph node so table layouts know how many columns to reserve for indentation.
- `get_color_for_dynalloc_state` / `set_color_for_dynalloc_state`: map SARIF/custom property enum values for dynamic-allocation state onto hard-coded colors used for node headers and edges.
- `m_src_nodes`, `m_dst_nodes`: sets identifying which source graph nodes participate in edges, so the renderer only emits GraphViz ports where needed.
- `m_src_node_to_port_id`, `m_dst_node_to_port_id`: maps from diagnostic graph nodes to concrete GraphViz `node_id`s with ports for edge statements.
- XML-backed HTML-like table generation: `xml::element` and `xml::printer` are used to create the HTML labels GraphViz accepts for plaintext nodes.

## Control flow
1. `make_dot_graph` simply constructs `state_diagram`.
2. `state_diagram` constructor first adds a global `node [shape=plaintext]` attribute statement so generated nodes can use HTML table labels.
3. It scans all edges in the input graph to precompute which nodes need source and destination ports.
4. It creates a root subgraph `cluster_memory_regions`, then recursively walks top-level input nodes through `on_input_state_node`.
5. `on_input_state_node` decides whether a node starts a renderable table (`stack`, `dynalloc_buffer`, `variable`) or instead becomes a nested cluster/subgraph (`globals`, `code`, `heap`, etc.).
6. For table-backed nodes, `on_node_in_table` recursively emits `<tr>` rows describing the node and its descendants. Specialized cases format stack headings, stack-frame titles, dynamic-allocation buffers, variables, elements, and fields. Padding/other nodes are ignored.
7. While rows are emitted, `maybe_add_src_port` and `maybe_add_dst_port` attach GraphViz ports to the relevant table cells and record the mapping for later edge emission.
8. After node/subgraph creation is complete, the constructor iterates the input edges again, looks up both endpoint ports, creates `dot::edge_stmt`s, and colors them according to the destination node's dynamic-allocation state.

## Dependencies
- Base graph model: `diagnostics/digraphs.h` indirectly through `diagnostics/state-graphs.h`.
- Custom state-node property schema: `custom-sarif-properties/state-graphs.h`.
- GraphViz AST/output classes: `graphviz.h`.
- XML helpers used to synthesize GraphViz HTML labels: `xml.h`, `xml-printer.h`.
- Localization and logical location naming: `intl.h`, `logical_locations::manager`.

## Integration points
- Consumes property bags attached to `diagnostics::digraphs::node` instances. The renderer expects the producer to populate properties such as node kind, dynamic-allocation state, extents, type, name, index, and `value_str`.
- Uses `logical_locations::manager::get_short_name` to turn stack-frame logical locations into user-facing frame titles.
- Returns a generic `dot::graph`, so downstream code can serialize the result through existing GraphViz support without depending on implementation details of this file.
- Shares semantic vocabulary with custom SARIF properties, meaning changes to the property schema can directly break rendering assumptions here.

## Risks
- Rendering is schema-coupled. Missing or inconsistent node properties trigger `gcc_assert` or `gcc_unreachable`, especially for variable/field/element nodes and enum decoding.
- The decision tree in `starts_node_p` and `get_label_for_node` is selective; newly introduced node kinds need explicit support or they will either disappear, render without useful labels, or fail assertions elsewhere.
- Port creation depends on nodes participating in edges and on table-cell placement. If a node shape changes so the relevant cell no longer gets a port, edges will silently skip due to failed port lookups.
- Visual styling is hard-coded, including colors borrowed from other HTML diagnostics code. Theme drift across diagnostic outputs is possible if one side changes and the other does not.

## Test/build signals
- There are no selftests in this file.
- Defensive build signals are assertion-heavy: unknown enum values use `gcc_unreachable`, required string properties use `gcc_assert`, and null region ids are rejected.
- The implementation is relatively small and deterministic, so practical validation likely comes from analyzer/diagnostic tests that serialize or inspect generated state graphs rather than unit tests local to this file.
