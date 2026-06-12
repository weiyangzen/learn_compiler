# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/infer.mli

## Purpose
Declares the public API for Menhir’s nonterminal type inference and dependency-query subsystem.

## Important APIs/Data Structures
- `ntvar`.
- `infer`.
- `depend`.
- `write_query`.
- `read_reply`.

## Control Flow
The interface shows two categories of entry points: transforming a grammar (`infer`, `read_reply`) and terminal command-style operations that do not return (`depend`, `write_query`).

## Dependencies
The public surface depends only on `UnparameterizedSyntax.grammar` plus the `'never_returns` convention.

## Integration Points
`Front` is the main consumer, using these functions to implement CLI inference modes.

## Risks
The signature cannot express external tool requirements or filesystem side effects, so callers must understand those operational constraints separately.

## Test/Build Signals
Compile-time signature matching is simple; runtime validation comes from inference-mode CLI behavior.
