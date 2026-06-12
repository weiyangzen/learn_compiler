# Research: sources/ccache/src/ccache/storage/remote/client.hpp

## Purpose
Declares the typed client interface for the remote storage helper IPC protocol.

## Important APIs/data structures
The key type is `storage::remote::Client`. The header defines protocol version `k_protocol_version`, capability enum values `get_put_remove`, `info`, and `exists`, status codes `ok`, `noop`, and `error`, plus `Failure`, `Error`, `InfoResponse`, and `PutFlags`.

## Control flow
The API shape exposes a session-oriented lifecycle: construct with timeout policy, `connect`, issue request methods, optionally `stop`, then `close`. Private helpers show the internal split between greeting parsing, raw byte I/O, scalar decoding, and response-type-specific validation.

## Dependencies
Uses `Hash::Digest`, `util::BufferedIpcChannelClient`, platform-specific socket/pipe clients, and `tl::expected`.

## Integration points
The helper-backed remote storage path depends on this header as its wire client abstraction. Any server capability extension has to be reflected here so `HelperBackend` can negotiate and branch correctly.

## Risks
The protocol constants are embedded in the client, so mismatched server upgrades can fail at runtime. Because the class is noncopyable and owns transport state, careless reuse or double-connect attempts return explicit errors.

## Test/build signals
The header documents the protocol shape directly in code comments, making it a stable contract surface. The presence of `to_string(Client::Capability)` indicates logging and diagnostics are expected consumers.
