# Research: sources/bison/src/print-graph.c

## Purpose
`print-graph.c` emits a Graphviz representation of the generated parser automaton. It renders each LR state as a labeled node and transitions/reductions as graph edges, producing the `.gv`/graph report requested by Bison output settings.

## Important APIs/Data Structures
- `void print_graph(void)` is the public entry point.
- Internal helpers:
  - `print_core(struct obstack *, state *)` formats a state's item set into a Graphviz-safe node label,
  - `print_actions(state const *, FILE *)` emits shift/goto/error edges and reduction annotations,
  - `print_state(state *, FILE *)` emits one node plus its outgoing edges.
- Uses `struct obstack` to build escaped multiline labels efficiently.
- Consumes core LR automaton structures: `state`, `transitions`, `rule`, `itemset`, `symbols`, `ritem`.

## Control Flow
- `print_graph()` opens `spec_graph_file`, starts the graph with `start_graph()`, iterates over `states[]`, and closes the file via `finish_graph()` / `xfclose()`.
- `print_state()` builds the node label from either the kernel items or the full closure depending on `report_flag & report_itemsets`, then calls `output_node()`.
- `print_actions()` walks transitions:
  - solid edges for shifts,
  - dashed edges for gotos,
  - dotted edges for error transitions.
  It then delegates reduction visualization to `output_red()`.
- `print_core()` reproduces item displays in a compact label-oriented format, reusing the previous LHS to suppress redundant text and optionally including lookahead sets.

## Dependencies
- Depends on `graphviz.h` for `start_graph`, `finish_graph`, `output_node`, and `output_edge`.
- Uses grammar/automaton analysis layers from `closure.h`, `gram.h`, `lalr.h`, `lr0.h`, `state.h`, and `symtab.h`.
- Reads output settings from globals in `files.h`, `getargs.h`, and diagnostics/report flags from `complain.h` / `conflicts.h`.

## Integration Points
- Called by the reporting/output pipeline when graph output is requested.
- Shares the same state and symbol tables used by text/XML reports; it is another view over the already-built automaton, not a separate analysis pass.
- Graph consumers are external tools in the Graphviz ecosystem rather than internal Bison code.

## Risks
- Label formatting depends on correct escaping through `obstack_backslash`; incorrect escaping would break Graphviz parsing.
- The file assumes automaton data are fully built and internally consistent. Disabled/error transition invariants are guarded with `abort()`.
- Graph output is less richly structured than XML, so future feature additions can require manual label/edge protocol changes rather than schema extension.

## Test/Build Signals
- Successful graph generation produces a writable `spec_graph_file` with a complete node/edge set for `nstates`.
- `report_flag` combinations such as itemset and lookahead reporting materially change output and should be covered by regression tests.
- Rendering the generated graph with Graphviz is an external validation signal that escaping and edge formatting remain correct.
