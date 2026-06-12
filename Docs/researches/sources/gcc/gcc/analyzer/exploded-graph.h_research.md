# Research: sources/gcc/gcc/analyzer/exploded-graph.h

## Purpose
Defines the analyzer's core exploded-graph model: immutable `<program_point, program_state>` nodes, graph edges, worklist ordering, feasibility replay state, and the concrete `region_model_context` used while exploring and mutating analyzer state.

## Important APIs/Data Structures
- `impl_region_model_context`: bridges `region_model` callbacks back into diagnostics, path control, state lookup, uncertainty tracking, and custom edge bifurcation.
- `point_and_state`: hashable identity object for unique exploded nodes.
- `exploded_node`: immutable graph node with status tracking, saved diagnostics, location/stack-depth accessors, and leak/exception helpers.
- `exploded_edge`: graph edge over an optional `superedge`, optional `custom_edge_info`, and `m_could_do_work_p` for infinite-loop filtering.
- `interprocedural_call`, `interprocedural_return`, `rewind_info_t`: custom edge payloads for calls, returns, and longjmp-style rewinds.
- `stats`, `per_program_point_data`, `per_call_string_data`, `per_function_data`: aggregation structures for graph growth and summaries.
- `strongly_connected_components` and `worklist`: prioritize nodes using SCC order over the supergraph.
- `exploded_graph`: owns node uniquing maps, worklist, diagnostics, per-function/per-call-string stats, and major graph construction/processing entry points.
- `feasibility_problem` and `feasibility_state`: replay a path edge-by-edge against a `region_model` plus visited-supernode bitmap.

## Control Flow
- Analysis builds initial function-entry nodes with `add_function_entry`, then seeds and drains `worklist`.
- `get_or_create_node` uniquifies nodes by `point_and_state`; `add_edge` wires graph transitions and records whether an edge could perform visible work.
- `process_node` and `maybe_process_run_of_enodes` expand successors, diagnostics, and merges.
- Region-model callbacks flow through `impl_region_model_context`, which can warn, terminate a path, bifurcate into custom edges, and expose checker state maps by name.
- Later passes consume this graph for path reconstruction, infinite-loop detection, and infinite-recursion detection.

## Dependencies
- GCC analyzer foundations: `supergraph.h`, `program-state.h`, `region-model.h`, `sm.h`, `diagnostic-manager.h`.
- Generic infrastructure: `alloc-pool.h`, `fibonacci_heap.h`, `sbitmap.h`, `shortest-paths.h`.
- Relies on `custom_edge_info`, `pending_diagnostic`, `call_string`, and graph templates from `digraph`.

## Integration Points
- Central data structure used by most analyzer subsystems.
- Supplies hooks declared as implemented elsewhere: `detect_infinite_loops` and `detect_infinite_recursion`.
- `exploded_path`, `feasible_graph`, and checker-path emission rebuild or replay slices of this graph.
- `known_function` handling and state machines depend on `impl_region_model_context` and `exploded_graph::save_diagnostic`.

## Risks
- Node explosion and per-program-point limits are a core complexity risk; the header already exposes excess-node counters.
- Incorrect hashing/equality of `point_and_state` would corrupt node uniquing.
- `m_could_do_work_p`, worklist status, and custom-edge state updates are subtle correctness boundaries for loop/recursion diagnostics.
- Cross-file implementation concentration is high: many public methods are declared here and defined elsewhere, so behavior depends on consistent invariants.

## Test/Build Signals
- Entire file is part of analyzer-only builds and depends on `ENABLE_ANALYZER` consumers.
- Exposes debug/dump/JSON methods used by analyzer tracing and visualization.
- Presence of status enums, stats, and feasibility replay suggests heavy reliance on analyzer selftests and dump-based regression tests outside this header.
