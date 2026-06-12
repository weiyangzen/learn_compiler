# Research: sources/gcc/gcc/analyzer/ops.cc

## Purpose
`ops.cc` implements the analyzer's executable semantics for supergraph edges. It turns GIMPLE statements, CFG branches, phi applications, calls, EH dispatch, and special runtime constructs into `operation` executions that transform `program_state`, create exploded-graph edges, and attach path events used later by diagnostics.

## Important APIs/data structures
- `operation_context`: bundles the current `exploded_graph`, source `exploded_node`, and `superedge`, and exposes helpers such as `get_next_intraprocedural_point` and `add_outcome`.
- `operation` and subclasses: `gimple_stmt_op`, `call_and_return_op`, `control_flow_op`, `phis_for_edge_op`, `resx_op`, plus specializations for return, asm, switch, EH dispatch, `setjmp`, `longjmp`, and throws.
- `op_region_model_context` and `impl_path_context`: adapt region-model execution to analyzer path semantics, especially path termination and bifurcation via `custom_edge_info`.
- `rewind_context`: reconstructs dataflow transitions for diagnostic path rewinding by tracking region/value movement across operations.
- `call_summary_edge_info`: replays per-function summaries into caller state and annotates summary-based exploded edges.

## Control flow
- `operation_context::add_outcome` is the common sink: it runs `program_state::detect_leaks`, interns the destination node in the exploded graph, adds the exploded edge, and triggers recursion detection.
- `gimple_stmt_op::execute_on_state` is the default statement pipeline:
  1. clone the incoming `program_state`,
  2. run `region_model::on_stmt_pre`,
  3. invoke all state machines via `handle_on_stmt_for_state_machines`,
  4. run `region_model::on_call_post` for calls,
  5. emit the normal outcome unless the path was terminated,
  6. emit extra bifurcated outcomes for queued `custom_edge_info` cases such as multi-outcome calls.
- `greturn_op::execute` explicitly copies the return value into `DECL_RESULT` before advancing.
- `call_and_return_op::execute` first checks known-function and checker preconditions, then chooses one of three strategies:
  1. replay call summaries if enabled and available,
  2. step interprocedurally by pushing a call-string frame and creating an `interprocedural_call`,
  3. fall back to intraprocedural statement execution.
- `control_flow_op::execute` applies branch-specific constraints to the `region_model`, then lets state machines observe the control-flow statement, and only emits the edge if constraints are satisfiable and the path survives.
- `switch_case_op`, `ggoto_edge_op`, `gcond_edge_op`, and the EH dispatch subclasses specialize `apply_constraints` for the particular CFG edge.
- `phis_for_edge_op::execute` applies all phi mappings for a predecessor edge simultaneously, then purges constraint state involving overwritten widening svalues.
- `resx_op::execute` creates the immediate post-`resx` node and then asks the exploded graph to keep unwinding toward the next EH dispatch.

## Dependencies
- Core analyzer graph/state pieces: `exploded-graph.h`, `program-state.h`, `region-model.h`, `constraint-manager.h`, `analysis-plan.h`.
- Call handling: `call-details.h`, `call-summary.h`, `call-info.h`, `callsite-expr.h`.
- Diagnostic-path machinery: `checker-path.h`, `state-transition.h`.
- GCC IR and CFG support: GIMPLE headers, CFG/tree analysis headers, `cgraph.h`.

## Integration points
- Feeds `program_state::detect_leaks` on every outcome, so edge execution directly drives leak and stale-state reporting.
- Relies on `region_model` hooks (`on_stmt_pre`, `on_call_post`, `on_setjmp`, throw/longjmp handlers, constraint insertion) for memory/value semantics.
- Invokes every registered checker state machine for statement and precondition handling, making this file the main dispatcher between generic semantics and checker-specific semantics.
- Produces user-facing path events such as statement events, CFG-edge events, catch events, and `setjmp` events.
- Replays summaries produced elsewhere through `call_summary_replay`, linking interprocedural analysis planning with local edge execution.

## Risks
- Call handling is policy-heavy: summary replay, inlining, and intraprocedural fallback must stay coherent or the analyzer can diverge between precision and feasibility.
- Several cases are intentionally conservative or unfinished, including some EH region kinds and trivial `try_to_rewind_data_flow` implementations, which can limit diagnostic precision.
- Phi execution and branch constraint logic both mutate constraint state; mistakes there can silently produce infeasible or overly merged states.
- Bifurcation depends on `custom_edge_info` updating state consistently from the captured split point; bugs here can duplicate or lose path-specific effects.

## Test/build signals
- Built under `#if ENABLE_ANALYZER`.
- There are no selftests in this file, so confidence comes indirectly from the selftests in collaborating files and the analyzer's broader test suite.
- Logging hooks are extensive (`LOG_SCOPE`, pretty-printed states, summary traces), which is a strong debugging signal for runtime validation.
