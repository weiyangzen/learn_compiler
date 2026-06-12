# Research: sources/gcc/gcc/analyzer/ops.h

## Purpose
`ops.h` declares the operation hierarchy used by the analyzer to model one semantic step along a supergraph edge. It defines the abstract interfaces for executing statements, calls, control-flow filters, phi transfers, EH edges, and diagnostic-rewinding support.

## Important APIs/data structures
- `operation_context`: execution-time context with access to the exploded graph, source node, superedge, current state/point, and outcome creation.
- `rewind_context`: abstract interface for diagnostic dataflow rewinding, with callbacks for origin/flow events and destination/source region models.
- `operation`: abstract base with execution, feasibility simulation, event generation, bulk-merge hooks, and hand-rolled RTTI (`kind`, `dyn_cast_*` helpers).
- `gimple_stmt_op`: base for statement-shaped operations, exposing `execute_on_state`, `maybe_get_stmt`, and GIMPLE operand walking.
- Call-related types: `call_and_return_op`, `dump_op`, `setjmp_op`, `longjmp_op`, `cxa_throw_op`.
- Control-flow types: `control_flow_op`, `gcond_edge_op`, `ggoto_edge_op`, `switch_case_op`, `eh_dispatch_edge_op` and its concrete subclasses.
- `phis_for_edge_op`: models the simultaneous application of all phi assignments for a predecessor edge.

## Control flow
- The header encodes a two-layer execution model:
  1. `operation::execute` mutates or forks abstract state for the real exploded graph.
  2. `operation::execute_for_feasibility` replays a compatible version of the step on feasibility paths.
- `supports_bulk_merge_p` and `update_state_for_bulk_merger` expose whether an operation can participate in bulk merging; most operations opt out, while phi edges opt in.
- `control_flow_op` centralizes the idea that CFG edges are filters over the current state via subclass-defined `apply_constraints`.
- `call_and_return_op` centralizes call mapping utilities between caller and callee expressions (`map_expr_from_*`, argument/parameter mapping) so interprocedural diagnostics and summary replay can reuse one contract.
- `try_to_rewind_data_flow` on each subclass determines whether diagnostics can recover a precise backward story through that operation.

## Dependencies
- Depends on exception and GIMPLE-walking support via `except.h` and `gimple-walk.h`.
- Uses many forward-declared analyzer types: `exploded_graph`, `exploded_edge`, `program_state`, `program_point`, `checker_path`, `state_transition`, `superedge`, `region_model`, and others supplied by neighboring analyzer headers.

## Integration points
- `operation` is the interface consumed by supergraph/superedge machinery and by the exploded graph executor.
- The call-mapping utilities in `call_and_return_op` are used by diagnostics that need to translate interesting expressions across call boundaries.
- The bulk-merge hooks integrate with graph-state reduction strategies.
- `print_as_edge_label` gives both debugging and user-facing renderings for CFG/diagnostic visualizations.

## Risks
- This header defines a large, polymorphic surface area; small signature changes ripple through execution, feasibility checking, path diagnostics, and graph merging.
- Hand-coded RTTI via `kind` and `dyn_cast_*` requires subclasses and callers to stay synchronized.
- `update_state_for_bulk_merger` is unsafe by default (`gcc_unreachable`), so any subclass claiming bulk-merge support must implement it correctly.

## Test/build signals
- Header-only declarations; runtime validation depends on implementations in `ops.cc`.
- The interface is clearly designed for selftestable components, but direct tests are not declared here.
- Analyzer-only gating via `ENABLE_ANALYZER` applies in the implementation rather than the declaration file.
