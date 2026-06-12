# Research: sources/gcc/gcc/analyzer/ana-state-to-diagnostic-state.h

## Purpose
`ana-state-to-diagnostic-state.h` declares the analyzer-to-diagnostics graph conversion class that materializes `program_state` as a hierarchical diagnostics digraph.

## Important APIs/Data Structures
- Namespace alias:
  - `state_node_properties = custom_sarif_properties::state_graphs::node`
- `analyzer_state_graph : public diagnostics::digraphs::digraph`
  - public API:
    - constructor from `program_state` and `extrinsic_state`
    - `get_or_create_state_node(const region &)`
  - internal helper struct:
    - `pending_edge` from a source node to a destination region
  - private helpers for node creation, typed-region population, cluster processing, dynamic extent annotation, and id generation
- Internal maps/vectors:
  - region-to-node map
  - inferred types for untyped regions
  - pending edge vector

## Control Flow
- The header describes a staged builder:
  - region nodes are created or reused,
  - clusters become concrete-binding children,
  - typed regions are recursively decomposed,
  - deferred edges are resolved once destination nodes exist.
- The public surface is intentionally narrow; almost all detailed workflow stays private to the implementation.

## Dependencies
- Diagnostics graph abstractions from `diagnostics/state-graphs.h`.
- Source-location tracking from `tree-logical-location.h`.
- SARIF property declarations from `custom-sarif-properties/state-graphs.h`.
- Ambient analyzer types such as `program_state`, `extrinsic_state`, `region`, `binding_cluster`, `bit_range`, and `svalue`.

## Integration Points
- Used by `program_state` implementation to expose diagnostic graph generation.
- Defines the property vocabulary shared with SARIF/custom diagnostics consumers.
- Serves as the contract between analyzer internals and output serialization code.

## Risks
- The class has many private helpers and several maps keyed by raw region pointers, so object-lifetime assumptions are critical.
- Because the header exposes many analyzer-specific helper signatures, changes in region-model internals can force broad recompilation.
- `pending_edge` defers edge creation by region identity rather than a stable id, which is efficient but tightly coupled to region object stability.

## Test/Build Signals
- Standard include guard `GCC_ANALYZER_ANA_STATE_TO_DIAGNOSTIC_STATE_H`.
- No inline tests or assertions here.
- The rich private interface suggests most correctness checking is expected in the implementation and analyzer test suites rather than at the declaration layer.
