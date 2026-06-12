# Research: sources/gcc/libcody/client.cc

## Purpose
This file implements the libcody client-side request layer. It formats protocol messages for module and include-translation queries, sends them either to a direct in-process server or over file descriptors, and decodes the corresponding responses into `Packet` objects.

## Important APIs/Data Structures
- Client lifecycle and transport:
  - `Client::Client`, move operations, destructor
  - `CommunicateWithServer`
  - `MaybeRequest`
  - `Cork` / `Uncork`
- Response decoding helpers:
  - `ConnectResponse`
  - `PathnameResponse`
  - `OKResponse`
  - `IncludeTranslateResponse`
  - `ProcessResponse`
- Request methods:
  - `Connect`
  - `ModuleRepo`
  - `ModuleExport`
  - `ModuleImport`
  - `ModuleCompiled`
  - `IncludeTranslate`

## Control Flow
1. Each request method appends one protocol line to the write buffer and delegates to `MaybeRequest`.
2. If the client is corked, request codes are queued and a `PC_CORKED` packet is returned immediately.
3. Otherwise `CommunicateWithServer` flushes the write buffer and fills the read buffer, either by direct server callback or by FD I/O loops around `MessageBuffer::Write`/`Read`.
4. `ProcessResponse` lexes one response line, handles explicit `ERROR` messages, validates protocol shape, and dispatches to a request-specific decoder from `responseTable`.
5. `Uncork` batches queued requests into one message block and returns the in-order vector of decoded packets.

## Dependencies
- Depends on `internal.hh` and the public structures in `cody.hh`.
- Uses libc/string error helpers for user-visible communication failure strings.
- Relies on `MessageBuffer` semantics implemented in `buffer.cc`.

## Integration Points
- This is the public request path used by compilers or build-system clients consuming libcody.
- Can operate against an in-process `Server` or external file-descriptor transport, making it the main abstraction boundary for tests.
- Packet codes and request ordering must match the declarations in `cody.hh`.

## Risks
- Request/response coupling is positional; corked mode assumes the server returns responses in exactly the same order as queued requests.
- Move operations copy the union discriminator state manually, so misuse could corrupt direct-vs-FD transport mode.
- Error reporting is human-readable but not strongly typed, which limits programmatic recovery.

## Test/Build Signals
- Strong runtime signal: handshake, module lookup, and include translation all rely on this file.
- Good integration tests cover direct server mode, FD mode, corked batching, malformed responses, and version mismatch handling.
- Build signal: response parsing must stay synchronized with protocol tokenization in `buffer.cc`.
