# Research: sources/ccache/src/ccache/storage/remote/client.cpp

## Purpose
Implements the ccache-side IPC client for the remote storage helper protocol.

## Important APIs/data structures
Implements `storage::remote::Client` methods plus protocol opcodes `k_request_get`, `k_request_put`, `k_request_remove`, `k_request_stop`, `k_request_info`, and `k_request_exists`. Important data structures are `Client::Error`, `Client::InfoResponse`, `Client::PutFlags`, and the capability/status enums declared in the header.

## Control flow
`connect()` opens the IPC transport, reads the helper greeting, and caches protocol version and advertised capabilities. Each request method (`exists`, `get`, `info`, `put`, `remove`, `stop`) verifies connectivity, restarts the per-request timeout clock, serializes a request frame, and delegates response parsing to a specialized `receive_response_*` helper. `calculate_timeout()` clips every send/receive to the smaller of the data timeout and the remaining overall request timeout, so long operations fail as soon as the total request budget expires.

## Dependencies
Depends on `util::BufferedIpcChannelClient`, `util::Bytes`, and `tl::expected`, plus the `TRY`/`TRY_ASSIGN` helpers from `util/expected.hpp`. Transport-level failures come in as `util::IpcError` and are remapped to client-level timeout/error categories.

## Integration points
`remote/helper.cpp` uses this client to talk to helper daemons. Protocol framing here must stay consistent with the helper specification and with the server-side implementation outside this subset. Capability checks in `HelperBackend` rely on the `protocol_version`, `capabilities`, and `has_capability` APIs.

## Risks
The protocol uses host byte order for 64-bit lengths in `put()` and `receive_u64()`, so interoperability depends on both sides sharing that contract. Key length is hard-limited to 255 bytes by the wire format. Any capability or status-code drift between client and server produces runtime protocol errors rather than compile-time failures.

## Test/build signals
The code is deterministic and message-oriented, so protocol tests and helper integration tests are the likely validation path. The explicit status parsing and invalid-code branches show that protocol robustness against malformed peers is expected.
