# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/IncrementalEngine.ml

## Purpose
Defines the public incremental parsing, inspection, and symbol interfaces that generated parsers and runtime helpers expose.

## Important APIs/data structures
`INCREMENTAL_ENGINE` describes checkpoints, suppliers, parser loops, acceptance tests, stack inspection, and controlled environment manipulation. `SYMBOLS` defines typed terminals, nonterminals, and existential `xsymbol`. `INSPECTION` adds automaton queries such as `incoming_symbol`, `items`, `lhs`, `rhs`, `nullable`, `first`, and `feed`. `EVERYTHING` combines both layers.

## Control flow
This file has no executable implementation; its control flow is contractual. It documents the parser lifecycle from `offer`/`resume` through `loop`, error interception with `loop_handle` and `loop_handle_undo`, and advanced recovery operations like `pop`, `force_reduction`, and `feed`.

## Dependencies
Uses `General.stream` and `Lexing.position`, and references `EngineTypes` concepts indirectly through the abstract types.

## Integration points
`Engine.ml` implements the checkpoint and environment behavior declared here. `InspectionTableInterpreter.ml` implements the symbol and inspection side. `Printers.ml` and recovery code consume this interface.

## Risks
This API deliberately exposes powerful but dangerous hooks. Side-effecting semantic actions can be replayed by `acceptable` and `shifts`; `feed` and `force_reduction` rely on callers respecting stack and symbol invariants.

## Test/build signals
Signature conformance from `Engine.ml` and `InspectionTableInterpreter.ml`, plus successful generated-parser compilation in `--table` mode, are the key signals.
