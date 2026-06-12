# Research: sources/gcc/gcc/analyzer/supergraph.h

## Purpose
`supergraph.h` declares the analyzer's graph abstraction over GIMPLE CFGs. It defines the node, edge, and graph types used to represent program execution points across all analyzed functions, plus interfaces for graph dumping and post-build transformation passes.

## Important APIs/Data Structures
- `supergraph_traits`: plugs `supernode`, `superedge`, `supergraph`, and `supercluster` into the generic `digraph` framework and carries dot-dump arguments.
- `supergraph_dot_flags`: currently exposes `SUPERGRAPH_DOT_SHOW_BBS` for dump formatting.
- `saved_uids`: helper for assigning/restoring globally unique statement UIDs.
- `supergraph`:
  - lookup APIs for function entry/exit nodes, block endpoints, statement nodes, and phi edges;
  - dump/JSON/statistics APIs;
  - mutation/transformation entry points: `delete_nodes`, `fixup_locations`, `simplify`, `sort_nodes`, `add_node`.
- `supernode`: graph node with function, basic block, location metadata, original/current IDs, label, preserve flag, and state-merger flag.
- `superedge`: graph edge with optional analyzer `operation` plus optional backing CFG edge, dump/JSON methods, preservation logic, descriptions, and bulk-merge capability checks.
- `dot_annotator`: extension hook for adding extra node/graph dot content from external analyzer components.

## Control Flow
- The interface exposes a construction flow where the `supergraph` constructor builds nodes/edges, then optional follow-up passes fix locations, simplify, and sort nodes.
- Lookup methods (`get_node_for_function_entry`, `get_supernode_for_stmt`, `get_superedge_for_phis`) indicate that downstream execution engines navigate from GCC entities to supergraph nodes/edges rather than walking raw CFGs.
- Dump methods (`dump_dot_to_pp`, `dump_dot_to_file`, `dump_dot`) show that visualization is a first-class workflow, with optional annotators and exploded-graph SCC metadata.
- `reorder_nodes_and_ids` is private and implemented in `supergraph-sorting.cc`, emphasizing that ID rewrites are an internal normalization step.

## Dependencies
- Pulls in GCC graph and GIMPLE infrastructure: `ordered-hash-map.h`, `cfg.h`, `basic-block.h`, `cfgloop.h`, `gimple.h`, `gimple-iterator.h`, `digraph.h`, `except.h`.
- Includes `analyzer/ops.h`, making analyzer `operation` subclasses central to edge semantics.
- Depends on forward-declared analyzer types such as `logger`, `dot_annotator`, `exploded_graph`, and `region_model_manager`.

## Integration Points
- The header is the public contract between supergraph construction and the rest of the analyzer, especially exploded-graph building and diagnostics.
- `dot_annotator` allows external subsystems to enrich graph dumps without changing the core graph types.
- The presence of explicit hooks for location fixup, simplification, and sorting shows that sibling implementation files are expected to mutate graph structure after initial construction.

## Risks
- `supernode` exposes many fields publicly to implementation files and passes, which simplifies transformations but weakens encapsulation.
- IDs are mutable (`m_id`) while `m_original_id` is fixed, so code must be clear about which identity it relies on after sorting/simplification.
- Preservation semantics are distributed between node flags, edge flags, and later passes; missing a preserve condition could invalidate control-flow assumptions.

## Test/Build Signals
- Guarded by `ENABLE_ANALYZER`.
- The API includes multiple debugging surfaces: dot dumping, JSON export, stats logging, and printable descriptions.
- No tests in the header itself, but it is exercised by the construction and transformation implementations in the sibling `.cc` files.
