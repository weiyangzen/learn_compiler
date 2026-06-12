# Research: sources/cargo/credential/cargo-credential/examples/stdout-redirected.rs

## Purpose
Provides a minimal provider used to test how `cargo-credential` redirects stdin/stdout back to the attached console while reserving protocol JSON for the parent process.

## Important APIs/Data Structures
Defines `MyCredential` implementing `Credential` and deliberately prints one message to stderr and one to stdout before returning `Error::OperationNotSupported`.

## Control Flow
When `perform` runs, it emits an informational stderr line, prints a message to stdout that should go to the attached console rather than the protocol stream, and returns an unsupported-operation error. `main` passes the provider into `cargo_credential::main`.

## Dependencies
Uses only `cargo-credential` protocol types and standard I/O macros.

## Integration Points
This example directly exercises `cargo_credential::main` plus the console-redirection helper in `stdio.rs`, making the library's interactive I/O design observable in tests.

## Risks
The example is intentionally unusual because printing to stdout would normally corrupt a line-oriented JSON protocol. Its correctness depends entirely on the library's console redirection wrapper.

## Test/Build Signals
`tests/examples.rs` compiles and runs this example, asserting that the stdout message does not pollute the protocol output while the stderr message is preserved.
