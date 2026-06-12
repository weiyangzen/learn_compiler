# Research: sources/bison/src/print-graph.h

## Purpose
`print-graph.h` is the minimal public declaration for Graphviz report generation. It exists to expose the graph-output entry point without leaking implementation details.

## Important APIs/Data Structures
- `void print_graph(void);` is the sole API.
- No public data structures are defined here; all automaton and formatting details stay private to `print-graph.c`.

## Control Flow
- The header participates in control flow only by letting the broader output pipeline call `print_graph()` when graph reporting is enabled.

## Dependencies
- None beyond normal C include mechanics; it intentionally keeps the surface area small.

## Integration Points
- Included by code that orchestrates report generation.
- Shields callers from Graphviz-specific implementation headers and state-graph formatting internals.

## Risks
- Very low on its own; the main hazard is accidental signature drift relative to `print-graph.c`.

## Test/Build Signals
- Build breakage here would usually mean declaration/definition mismatch.
- Runtime validation comes from successful invocation of `print_graph()` and generation of the expected graph output file.
