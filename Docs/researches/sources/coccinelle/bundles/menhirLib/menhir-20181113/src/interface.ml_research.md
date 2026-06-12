# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/interface.ml

## Purpose
Builds the `.mli` interface for generated parsers, including the monolithic API, optional incremental API, and optional inspection API.

## Important APIs/Data Structures
- Public constants `excname`, `excdef`, `interpreter`, `incremental`, `inspection`.
- Type builders `entrytypescheme` and `entrytypescheme_incremental`.
- Interface builders `monolithic_api`, `inspection_api`, `incremental_engine`, `incremental_entry_points`, `incremental_api`, `interface`.
- `write` prints the final interface to `Settings.base ^ ".mli"`.

## Control Flow
The module first defines the parser exception contract, then constructs type schemes for entry points based on start-symbol OCaml types. `monolithic_api` emits token types, `Error`, and traditional parsing functions. If the table back-end is enabled, `incremental_api` emits an embedded `MenhirInterpreter` module that includes `MenhirLib.IncrementalEngine` types plus optional inspection API type instantiations, followed by an `Incremental` module containing start-entry constructors. `write` prints the assembled functorized interface.

## Dependencies
Uses `UnparameterizedSyntax`, `IL`, `CodeBits`, `TokenType`, `NonterminalType`, `Printer`, and `Settings`.

## Integration Points
This module is paired with parser implementation generation and with `Infer`, which writes mock `.mli` files through `Interface.write` for dependency and inference workflows.

## Risks
Correctness depends on matching MenhirLib module types exactly, especially with `with_types` substitutions. API shape varies with settings like `table`, `inspection`, and `external-tokens`, so configuration mismatches would surface as compile errors.

## Test/Build Signals
The immediate signal is whether generated `.mli` files compile against MenhirLib and the generated `.ml`. The `assert` guarding `TokenTypeOnly` catches misuse in build flows.
