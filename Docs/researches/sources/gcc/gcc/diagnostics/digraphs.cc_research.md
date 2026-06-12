# Research: sources/gcc/gcc/diagnostics/digraphs.cc

## Purpose
Implements property-bag access, cloning, SARIF serialization, dot conversion, and selftests for diagnostics digraphs, nodes, and edges.

## Important APIs/Data Structures
Implements `object` property getters/setters for string, integer, boolean, enum, array, and generic JSON properties. `digraph` provides `dump`, `make_json_sarif_graph`, `make_dot_graph`, `clone`, `add_edge`, and graph-kind accessors. `node` and `edge` implement SARIF serialization and cloning.

## Control Flow
Property setters lazily allocate a `sarif_property_bag`. `digraph::clone` deep-copies property bags, nodes, and edges while preserving edge endpoints through a node-mapping table. `make_dot_graph` delegates to the converter factory. Selftests build empty and nested graphs, compare SARIF and dot output strings, and verify enum/string property handling.

## Dependencies
Uses `graphviz.h`, `diagnostics/digraphs.h`, dot conversion headers, SARIF sink helpers, custom SARIF property definitions, JSON support, and selftest infrastructure.

## Integration Points
This is the runtime implementation behind the declarative API in `digraphs.h`. Structured sinks can serialize graphs to SARIF; text/debug paths can generate dot output for visualization.

## Risks
The cloning logic depends on accurate node-mapping between original and cloned graphs; any future node relationship added outside that mapping path would break edge reconstruction. Property access is dynamically typed against JSON values, so type mismatches silently fall back to defaults.

## Test/Build Signals
Includes targeted selftests for empty graphs, simple graphs with nested children and edge IDs, and enum/string property objects. The explicit golden-string comparisons make this file a strong signal for serialization stability.
