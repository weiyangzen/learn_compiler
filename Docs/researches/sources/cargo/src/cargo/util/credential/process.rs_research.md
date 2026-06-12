# Research: sources/cargo/src/cargo/util/credential/process.rs

## Purpose
This file implements Cargo's full external credential-process protocol client. Unlike the simple adapter, it exchanges structured JSON hello/request/response messages with a subprocess.

## Important APIs/data structures
- `CredentialProcessCredential { path }`: provider bound to an executable path.
- `new`: constructor from a string path.
- `run`: internal protocol driver over an already-spawned child.
- `perform`: spawns the child and translates protocol failures into `cargo_credential::Error`.

## Control flow
`perform` launches the provider with `--cargo-plugin`, piping stdin/stdout. `run` then:
1. Reads a JSON `CredentialHello`.
2. Verifies protocol-version compatibility.
3. Serializes and sends a `CredentialRequest`.
4. Reads a JSON `Result<CredentialResponse, Error>`.
5. Closes stdin and waits for a clean child exit.
If running the provider itself fails, `perform` best-effort kills the child before returning the error.

## Dependencies
It uses `std::process`, buffered I/O, `anyhow::Context`, `serde_json`, and multiple `cargo_credential` protocol types.

## Integration points
This is another built-in credential provider exposed via the credential module and used when Cargo is configured to delegate auth to an external plugin-like process.

## Risks
- Protocol compatibility is pinned to `PROTOCOL_VERSION_1`; future protocol evolution must preserve negotiation.
- The implementation assumes one-line JSON messages and a cooperative child that exits after stdin closes.
- The abnormal-exit error message formatting contains a stray backtick in the status string, indicating a small diagnostic bug.

## Test/build signals
No tests are present. The explicit hello/version handshake and child cleanup path are the main correctness signals.
