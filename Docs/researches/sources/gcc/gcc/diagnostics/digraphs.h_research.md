# Research: sources/gcc/gcc/diagnostics/digraphs.h

## Purpose
Declares the diagnostics graph model used to attach structured directed graphs to diagnostics and SARIF output.

## Important APIs/Data Structures
`object` is the common property-bag base. `digraph` owns nodes, edges, ID maps, description, graph kind, and edge-ID generation. `node` stores an ID, optional label, child nodes, physical location, and logical location. `edge` stores unique ID, optional label, and source/destination node references.

## Control Flow
Callers build a `digraph`, add nodes and edges, optionally attach labels and JSON/SARIF properties, then serialize through `make_json_sarif_graph` or `make_dot_graph`. Child nodes allow nested graph structure while edges may connect across nesting levels.

## Dependencies
Depends on JSON support, `tristate`, logical-location keys, and forward declarations for Graphviz and SARIF helper types.

## Integration Points
Used by diagnostics contexts and sinks to transport graph data as part of structured output. The property bag design intentionally matches SARIF graph/node/edge concepts, making round-tripping straightforward.

## Risks
The API exposes graph mutation directly and relies on callers to maintain semantic consistency between nesting and edges. IDs must remain unique within maps, and many relationships are represented by raw references, so node lifetime is graph-owned and non-transferable.

## Test/Build Signals
The paired implementation file contains selftests for serialization and cloning, indicating this header is intended as a reusable diagnostics-internal graph contract rather than one-off sink state.
