# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/dot.ml

## Purpose
Provides a small standalone Graphviz DOT emitter for Menhir graph visualizations without depending on `ocamlgraph`.

## Important APIs/Data Structures
- Presentation enums: `orientation`, `rankdir`, `ratio`, `style`, `shape`, and `size`.
- `module Print(G)` expects `name`, `successors`, and `iter` over a vertex type.
- `Print(G).print` writes a complete DOT graph with configurable graph-level attributes.

## Control Flow
`print` writes the graph header and global formatting directives, then performs two passes over `G.iter`: one to emit vertex declarations with labels and styles, and one to emit edges by asking `G.successors` for outgoing arcs. Styling helpers translate OCaml variants into DOT attribute fragments.

## Dependencies
Only depends on `Printf`; it is intentionally generic and not tied to Menhir grammar data structures.

## Integration Points
Any Menhir submodule that can expose vertices plus iteration/successor callbacks can reuse this printer for automata or dependency graphs.

## Risks
Labels are inserted directly into quoted DOT strings, so upstream callers must avoid malformed or unescaped content. The interface assumes deterministic iteration if stable output matters.

## Test/Build Signals
Compilation is trivial. Practical validation comes from viewing emitted DOT with Graphviz and ensuring node/edge styling matches expectations.
