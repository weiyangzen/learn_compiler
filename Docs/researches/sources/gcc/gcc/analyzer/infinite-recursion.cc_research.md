# Research: sources/gcc/gcc/analyzer/infinite-recursion.cc

## Purpose
Implements `-Wanalyzer-infinite-recursion` by detecting re-entry into the same function with effectively unchanged memory state and by rejecting cases where conjured values influenced the recursive control flow.

## Important APIs/Data Structures
- `infinite_recursion_diagnostic`: emits CWE-674, customizes entry/final events, exports SARIF properties, and validates feasible paths.
- `find_previous_entry_to`: backward graph walk to locate the earlier entrypoint for the same function.
- `remap_enclosing_frame`: maps a region from the new recursive frame to the equivalent region in the prior frame.
- `contains_unknown_p`, `sufficiently_different_region_binding_p`, `sufficiently_different_p`: compare region-model state across recursion levels.
- `fedge_uses_conjured_svalue_p` and `expr_uses_conjured_svalue_p`: suppress reports when unknown/conjured values controlled branching.
- `exploded_graph::detect_infinite_recursion`: entrypoint for the pass.

## Control Flow
- The pass only examines function-entry exploded nodes whose call string contains the top-of-stack function at least twice.
- It finds the previous entrypoint for that function by backward traversal through predecessors.
- If store contents across the two recursion levels differ enough to suggest a decreasing variant, the path is ignored.
- Otherwise a pending diagnostic is emitted at the callsite location from the top of the call string.
- During path emission, the diagnostic rewrites entry events to distinguish initial entry vs recursive re-entry and filters out paths where conjured values affected control flow.

## Dependencies
- GCC CFG, GIMPLE, diagnostics/SARIF support.
- Analyzer components: `call-string`, `region-model`, `store`, `constraint-manager`, `feasible-graph`, `checker-path`, `exploded-graph`.

## Integration Points
- Declared in `exploded-graph.h` and invoked during graph construction when new entry nodes are added.
- Relies on region and frame abstractions from `region-model` to compare state across stack depths.
- Uses feasible-graph-derived path filtering to reduce false positives.

## Risks
- State comparison is heuristic and deliberately treats `UNKNOWN` values as evidence against reporting, which can hide real infinite recursion under complexity loss.
- Frame remapping only expects decl and vararg regions at the topmost entrypoint; unexpected region kinds trigger `gcc_unreachable`.
- Backward predecessor search assumes graph connectivity accurately reflects recursive call history.

## Test/Build Signals
- Analyzer-only warning implementation with CWE and SARIF metadata.
- Custom checker-path event text indicates expected regression coverage via emitted warning traces, not just presence/absence of diagnostics.
