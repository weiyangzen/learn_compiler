# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InputFile.mli

## Purpose
Exposes the abstract handle for current-input-file tracking and source-chunk extraction.

## Important APIs/data structures
`input_file` stays abstract. Public functions cover file registration, retrieval, equality/order, scoped content installation, and `chunk`.

## Control flow
The interface implies a lifecycle: call `new_input_file`, optionally install file contents with `with_file_contents`, then query locations or file identity.

## Dependencies
Depends on `Lexing.position` for source slicing.

## Integration points
This abstraction lets diagnostics and printers use stable file identities without seeing the mutable global implementation.

## Risks
The signature does not encode initialization requirements, so misuse remains a runtime concern.

## Test/build signals
Successful downstream diagnostics and correct ordering across multiple input files are the relevant signals.
