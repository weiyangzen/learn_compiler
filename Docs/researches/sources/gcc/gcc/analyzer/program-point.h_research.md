# Research: sources/gcc/gcc/analyzer/program-point.h

## Purpose
`program-point.h` declares the analyzer's location abstraction: a fine-grained supergraph position paired with a call string representing interprocedural context.

## Important APIs/data structures
- `format`: tiny helper controlling whether printed output uses spaces or newlines.
- `program_point` fields:
  - `m_snode`: current supernode, or `nullptr` for the origin,
  - `m_call_string`: canonical call-string context.
- Key APIs:
  - printing/dumping/JSON conversion,
  - hashing and equality,
  - function/location accessors,
  - stack-depth computation,
  - `state_merge_at_p`,
  - factory helpers for origin and function entry,
  - `pop_from_call_stack`,
  - `validate`,
  - `effectively_intraprocedural_p`.

## Control flow
- The header establishes that stack depth is derived from call-string length plus one, except for the origin.
- `state_merge_at_p` delegates to the supernode's merger flag, exposing a graph-level policy to higher layers.
- `effectively_intraprocedural_p` is declared as a static comparison helper for clients that need a more semantic notion of “same frame” than raw equality.

## Dependencies
- Depends on `pretty-print.h`, `analyzer/call-string.h`, and `analyzer/supergraph.h`.

## Integration points
- Program points are central keys for exploded-graph nodes and state merging.
- The location and function accessors are consumed by diagnostics, logging, and call/stack-sensitive analysis logic.

## Risks
- The class is intentionally lightweight and relies on external lifetime/canonicalization of `supernode` and `call_string`.
- Pointer equality for `call_string` is efficient but requires the rest of the analyzer to preserve canonical instances.

## Test/build signals
- Pure declaration file; runtime behavior is defined in `program-point.cc`.
- The interface exposes explicit `validate`, indicating the type is expected to maintain strong structural invariants.
