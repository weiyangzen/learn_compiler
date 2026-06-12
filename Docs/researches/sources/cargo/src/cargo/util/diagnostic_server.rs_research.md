# Research: sources/cargo/src/cargo/util/diagnostic_server.rs

## Purpose
This file implements a small localhost TCP channel for `cargo fix` diagnostics. It lets subprocesses emit structured fix/migration messages back to a parent process in a cross-platform way and provides a printer for rendering those messages to Cargo's shell/reporting UI.

## Important APIs/data structures
- `Message`: serializable enum for migration, fix progress, and failure scenarios.
- `Message::post`: client-side send helper using the server address from `__CARGO_FIX_DIAGNOSTICS_SERVER`.
- `DiagnosticPrinter`: shell-facing renderer with deduplication and bug-report guidance.
- `RustfixDiagnosticServer` and `StartedServer`: listener setup and server-thread lifecycle.

## Control flow
Parents create `RustfixDiagnosticServer`, inject its address into child processes with `configure`, and call `start` with an `on_message` callback. Children call `Message::post`, which connects, writes JSON, shuts down the write side, and waits for the server to close. The server thread accepts connections one at a time, reads the full payload, deserializes `Message`, and invokes the callback. `DiagnosticPrinter::print` then formats messages into shell statuses or structured reports with help text and deduplication.

## Dependencies
It uses TCP sockets, threads, atomics, `serde`, `cargo_util::ProcessBuilder`, shell-reporting types, `Edition`, `GlobalContext`, and the crate-local `LOCALHOST` constant.

## Integration points
This module integrates with `cargo fix`, rustfix/rustc wrappers, and Cargo's shell/report infrastructure. Bug-report URLs depend on whether the workspace wrapper is `clippy-driver`.

## Risks
- Communication is best-effort and local-only; malformed JSON is logged and dropped.
- The single-threaded accept loop is simple but not high-throughput.
- Message ordering relies on connection lifetime comments rather than a stronger protocol.

## Test/build signals
There are no unit tests. Strong signals include structured message typing, explicit shutdown behavior, and `Drop`-based server teardown that wakes the accept loop cleanly.
