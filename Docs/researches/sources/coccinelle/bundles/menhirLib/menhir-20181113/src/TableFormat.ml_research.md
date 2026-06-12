# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/TableFormat.ml

## Purpose
This file defines the runtime table contract used by table-based generated parsers and by `TableInterpreter`.

## Important APIs/Data Structures
- `module type TABLES` bundles token decoding, compressed parse tables, semantic-action arrays, and optional trace strings.
- Core table fields are `default_reduction`, `error`, `action`, `lhs`, `goto`, `start`, and `semantic_action`.
- The interface documents exact encodings for shift, reduce, goto, and default-reduction entries.

## Control Flow
There is no executable logic here; the value is in the specification. The comments define the order in which the runtime must check default reductions, consult the error bitmap, decode action opcodes, and map productions to semantic actions.

## Dependencies
It depends on `PackedIntArray`, `EngineTypes`, and OCaml `Obj.t` for erased semantic values.

## Integration Points
Generated table backends must instantiate this signature exactly, and `TableInterpreter.MakeEngineTable` consumes it to expose the engine-facing API. The optional `trace` arrays feed runtime debugging output.

## Risks
This contract is brittle: an off-by-one in `start`, a mismatched row-displacement encoding, or a wrong terminal width in `error` would silently corrupt parser behavior.

## Test/Build Signals
The documentation implies strong golden tests for encoding/decoding: default reductions bypass lookahead, action opcodes decode correctly, `goto` uses `1 + state`, and the semantic-action array excludes start productions.
