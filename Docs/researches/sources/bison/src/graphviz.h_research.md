# Research: sources/bison/src/graphviz.h

## Purpose
This header defines the narrow API for emitting Graphviz DOT from Bison's state machine structures. It separates report-generation clients from the implementation details in `graphviz.c`.

## Important APIs/Data Structures
The interface consists of `start_graph`, `output_node`, `output_edge`, `output_red`, and `finish_graph`. It depends on `state.h` for `state` and `reductions` types, but does not define new data structures of its own.

## Control Flow
There is no executable logic here. The sequencing contract is implicit: start a graph, emit nodes and edges, optionally emit reduction diamonds, then finish the graph.

## Dependencies
The only direct include is `state.h`, which keeps the header focused on automaton-level consumers.

## Integration Points
Any graph/report module that already has `state` objects and reductions can include this header to produce DOT without knowing how labels, colors, or reduction nodes are encoded internally.

## Risks
The API is simple but stateful at the stream level: callers must use it in the intended order and provide pre-escaped semantic labels consistent with the implementation contract. Because the header exposes raw `FILE *` APIs, misuse is possible if multiple output formats are interleaved on the same stream.

## Test/Build Signals
`local.mk` includes this header and its implementation in the main program sources. Integration testing is effectively the graph-reporting path; there are no standalone invariants beyond the function signatures.
