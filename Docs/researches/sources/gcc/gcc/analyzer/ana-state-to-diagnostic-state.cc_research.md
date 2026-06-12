# Research: sources/gcc/gcc/analyzer/ana-state-to-diagnostic-state.cc

## Purpose
`ana-state-to-diagnostic-state.cc` converts an `ana::program_state` into a diagnostics-oriented graph representation. The result is a structured state graph suitable for SARIF or other diagnostic consumers, with nodes for regions, bindings, typed substructure, and pointer edges.

## Important APIs/Data Structures
- Attribute helpers:
  - `set_wi_attr`
  - `set_type_attr`
  - `set_bits_attr`
  - `set_value_attrs`
- Main class: `analyzer_state_graph`, derived from `diagnostics::digraphs::digraph`
- Internal state:
  - `m_region_to_state_node_map`
  - `m_types_for_untyped_regions`
  - `m_pending_edges`
  - `m_logical_loc_mgr`
- Binding representation:
  - `concrete_bindings_t` as `std::map<bit_range, const svalue *>`
  - helper nodes for concrete bindings and typed region decomposition
- Program-state integration:
  - `program_state::make_diagnostic_state_graph`
  - `program_state::dump_sarif`

## Control Flow
- `analyzer_state_graph` constructor drives the translation:
  - scans store bindings to infer user-friendly types for otherwise untyped heap regions,
  - creates stack frames top-down,
  - creates nodes for bound memory clusters,
  - annotates nodes with checker state-machine information,
  - resolves deferred pointer edges from `m_pending_edges`.
- `get_or_create_state_node` memoizes node construction by region pointer.
- `create_state_node` selects node kind from `region::get_kind()`, assigns ids, names, logical locations, and dynamic extent properties where applicable.
- `create_state_nodes_for_binding_cluster` gathers concrete bindings, ensures pointed-to regions exist, attaches a concrete-bindings child node, then optionally overlays typed decomposition using either the region's own type or an inferred one.
- `populate_state_node_for_typed_region` recursively expands arrays into indexed elements and records into fields/padding regions, attaching values and queuing pointer edges when bound svalues reference other regions.

## Dependencies
- Diagnostics graph/SARIF infrastructure from `diagnostics/state-graphs.h` and `diagnostics/sarif-sink.h`.
- Analyzer semantic state from `region-model.h`, `program-state.h`, and `record-layout.h`.
- Custom SARIF property enums from `analyzer/ana-state-to-diagnostic-state.h` and `custom-sarif-properties/state-graphs.h`.

## Integration Points
- Bridges analyzer internals to diagnostics consumers by giving `program_state` a `make_diagnostic_state_graph` method.
- Uses checker state-machine hooks `add_state_to_state_graph` and `add_global_state_to_state_graph`, so individual state machines can enrich the output graph.
- Uses `tree_logical_location_manager` to attach source-level locations to frame nodes.
- The emitted graph shape reflects analyzer region hierarchy and store bindings, making it a likely dependency for future rich state visualizers.

## Risks
- Untyped-region inference is heuristic: it only uses pointed-to types seen in bindings and explicitly notes missing vtable-based fallback logic.
- `show_child_state_node_for_child_region_p` scans all concrete bindings linearly for intersection, which may become costly on dense clusters.
- Several region kinds are currently collapsed into generic `other` nodes, so consumers should not assume exhaustive semantic fidelity.
- Array decomposition only proceeds for concrete integer bounds; symbolic or incomplete domains are silently skipped.

## Test/Build Signals
- Entire file is gated by `#if ENABLE_ANALYZER`.
- Uses `gcc_assert` heavily to enforce non-null types, value presence, and impossible region kinds.
- No embedded selftests in this file; verification likely comes from analyzer regression tests and SARIF/state-graph consumers.
- The `dump_sarif` path provides a practical manual/debug signal for whether graph generation succeeds.
