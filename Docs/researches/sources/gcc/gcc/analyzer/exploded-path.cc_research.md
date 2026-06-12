# Research: sources/gcc/gcc/analyzer/exploded-path.cc

## Purpose
Implements path utilities over an exploded graph: statement lookup within a path, feasibility replay, textual dumping, logging, and path reversal.

## Important APIs/Data Structures
- `diagnostic_state::dump_to_pp` / `dump`: prints human-readable diagnostic-state snapshots.
- `exploded_path::find_stmt_backwards`: finds the last edge corresponding to a target statement, with phi-specific matching via `phis_for_edge_op`.
- `exploded_path::get_final_enode`: returns the destination node of the last edge.
- `exploded_path::feasible_p`: replays path constraints using `feasibility_state`, optionally returning a `feasibility_problem`.
- `dump_to_pp`, `dump_to_file`, `maybe_log`, `reverse`: formatting and utility operations over `m_elements`.

## Control Flow
- `feasible_p` initializes a fresh `feasibility_state` from engine model manager plus supergraph, then iterates each stored edge.
- Each edge is applied with `feasibility_state::maybe_update_for_edge`; the first rejected constraint aborts replay and is packaged into `feasibility_problem`.
- Dump/log functions iterate the path sequentially, printing source/destination node ids, program points, and optional `state_transition` annotations.

## Dependencies
- `analyzer/common.h`, `exploded-path.h`.
- Runtime dependencies on `engine`, `exploded_graph`, `feasibility_state`, `rejected_constraint`, `logger`, and pretty-printer facilities.

## Integration Points
- Used by diagnostic path emission and path feasibility checking.
- `find_stmt_backwards` supports mapping emitted diagnostics back to statement occurrences, including phi handling.
- `maybe_log` and dump helpers feed analyzer debug logs and file-based dumps.

## Risks
- Feasibility replay assumes stored edges are ordered and the path is non-empty when `get_final_enode` is called.
- Phi handling is specialized; any future edge op encoding changes could make `find_stmt_backwards` miss uses.
- File dump uses `fopen` without surfacing errors.

## Test/Build Signals
- Compiled only under `ENABLE_ANALYZER`.
- Logging, dump, and feasibility-problem creation are strong indicators of regression-test support through analyzer dump files and path-sensitive warning tests.
