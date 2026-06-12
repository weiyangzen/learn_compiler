# Research: sources/cargo/credential/cargo-credential/src/lib.rs

## Purpose
Implements the Cargo credential-provider protocol and the main helper API for writing providers. It owns the JSON message types, provider trait, top-level protocol loop, token prompting helper, and unsupported-provider fallback.

## Important APIs/Data Structures
Key public items are `CredentialHello`, `CredentialRequest`, `RegistryInfo`, `Action`, `LoginOptions`, `Operation`, `CredentialResponse`, `CacheControl`, `PROTOCOL_VERSION_1`, the `Credential` trait, `main`, `read_line`, and `read_token`. It also re-exports `Error` and `Secret`.

## Control Flow
`main` wraps `doit`, converting failures into serialized `Err(...)` responses. `doit` first writes a hello message listing supported protocol versions, then enters a loop reading one request per stdin line, deserializing it, temporarily redirecting stdin/stdout to the console while calling `credential.perform`, and finally serializing the result back to stdout. `deserialize_request` enforces the supported protocol version, and `read_token` either returns a provided token or prompts the user interactively via stderr/stdin.

## Dependencies
Uses `serde`/`serde_json` for protocol messages, `time` for expiring cache entries, the local `error`, `secret`, and `stdio` modules, and standard I/O APIs.

## Integration Points
This file is the central contract between Cargo and external credential helpers. All concrete backends in the subtree rely on these protocol types and on the interactive-stdio boundary managed by `stdin_stdout_to_console`.

## Risks
Protocol versioning is explicit, so any future breaking changes require careful multi-version support. The line-oriented JSON loop assumes providers never write protocol-breaking text to stdout outside the wrapped console redirection path.

## Test/Build Signals
In-file tests cover unsupported versions, cache-control serialization, response serialization, and request parsing including unknown variants. The example tests further validate real protocol-loop behavior.
