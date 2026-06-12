# Research: sources/gcc/gcc/analyzer/infinite-loop.cc

## Purpose
Implements `-Wanalyzer-infinite-loop` by scanning the exploded graph for cycles with exactly one feasible successor at each step, no visible work, no ambiguous control flow, and no escape from the cycle.

## Important APIs/Data Structures
- `infinite_loop`: captures loop entry node, report location, and the loop's exploded edges.
- `perpetual_start_cfg_edge_event` and `looping_back_event`: specialized checker-path events used to narrate the repeating branch and backedge.
- `infinite_loop_diagnostic`: pending diagnostic that emits CWE-835 and appends loop-edge events after the pruned path reaches the loop.
- `get_in_edge_back_edge`: detects whether a node has an incoming CFG DFS backedge.
- `infinite_loop_checking_context`: rejects control-flow checks that are not definite during replay.
- `starts_infinite_loop_p`: core detector.
- `exploded_graph::detect_infinite_loops`: graph-wide pass that deduplicates warnings.

## Control Flow
- The pass iterates all exploded nodes, skipping nodes already covered by a previously reported loop.
- `starts_infinite_loop_p` first requires an incoming backedge, then replays forward using `feasibility_state`.
- At each node it rejects unprocessed nodes, ambiguous conditions, multiple feasible successors, and edges marked `could_do_work_p`.
- If replay returns to the original node, it builds an `infinite_loop` object; otherwise the candidate is discarded.
- Diagnostics are recorded with a `pending_location` and later expand emitted checker paths with custom loop events.

## Dependencies
- Analyzer graph/path infrastructure: `exploded-graph.h`, `feasible-graph.h`, `checker-path.h`, `constraint-manager.h`, `region-model.h`.
- GCC CFG and diagnostics support, including SARIF output.

## Integration Points
- Called through `exploded_graph::detect_infinite_loops`.
- Depends on `exploded_edge::could_do_work_p`, which is set during normal node processing elsewhere.
- Optional `flag_dump_analyzer_infinite_loop` produces a feasible-graph `.dot` dump for debugging.

## Risks
- Highly heuristic: any missed `could_do_work_p` update or overly conservative ambiguity rejection changes warning behavior significantly.
- Requires processed nodes; unfinished analysis suppresses reports rather than risking false positives.
- Location selection can fall back awkwardly when merger nodes or artificial CFG loci obscure user code.

## Test/Build Signals
- Built as analyzer-only functionality.
- Emits CWE metadata and SARIF properties, indicating integration with structured diagnostics tests.
- `.dot` dump support and extensive logging are strong debugging/test signals.
