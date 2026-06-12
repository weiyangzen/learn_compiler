# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/dot.mli

## Purpose
Defines the reusable graph-printing API for DOT output.

## Important APIs/Data Structures
- Public formatting enums `size`, `orientation`, `rankdir`, `ratio`, `style`, `shape`.
- `module Print(G)` with `print` supporting optional graph configuration flags.

## Control Flow
The interface expresses a simple model: callers provide iteration over vertices and successors, then invoke `print` to serialize a graph.

## Dependencies
The signature is self-contained and generic over vertex type.

## Integration Points
Acts as a lightweight abstraction point for any graph visualization step in Menhir.

## Risks
Because vertex labels and names are opaque strings, misuse can generate invalid DOT even though the OCaml types line up.

## Test/Build Signals
Type-checking ensures graph providers satisfy the required callbacks. Runtime verification is visual or via Graphviz parsing.
