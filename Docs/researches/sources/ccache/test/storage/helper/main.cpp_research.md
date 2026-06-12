# Research: sources/ccache/test/storage/helper/main.cpp

## Purpose
This file implements a deliberately simple in-memory storage helper used by ccache integration tests to exercise the storage helper protocol over Unix sockets or Windows named pipes.

## Important APIs/Data Structures
- Protocol constants define version, capabilities, request types (`REQ_GET`, `REQ_PUT`, `REQ_REMOVE`, `REQ_STOP`, `REQ_INFO`, `REQ_EXISTS`), and response status codes.
- `IpcServer` owns the endpoint, idle-timeout state, last-activity timestamp, and an in-memory `std::unordered_map<std::string, std::vector<uint8_t>>` backing store.
- Core methods include `recv_exact`, `send_data`, `send_error`, per-request handlers (`handle_exists/get/info/put/remove/stop`), `handle_client`, and platform-specific `run`.
- Logging utilities `log_msg` and `fail` write to `CRSH_LOGFILE` when configured.

## Control Flow
`main` reads `CRSH_LOGFILE`, `CRSH_IPC_ENDPOINT`, `CRSH_URL`, and optional `CRSH_IDLE_TIMEOUT` from the environment, logs startup parameters, constructs `IpcServer`, and calls `run`. `run` creates either a Windows named pipe or a Unix-domain socket, waits for connections with periodic idle-timeout checks, and passes each connection to `handle_client`. `handle_client` sends the greeting/capability banner, then loops reading one-byte request types and dispatching to the appropriate handler. The individual handlers decode binary request payloads, mutate or query `m_storage`, and emit compact binary responses with either `STATUS_OK`, `STATUS_NOOP`, or `STATUS_ERROR`.

## Dependencies
This helper depends on ccache utility headers for defer, filesystem, formatting, strings, time, and Windows compatibility, plus standard socket/Windows IPC APIs depending on platform. It also uses `util::parse_unsigned` for idle-timeout parsing.

## Integration Points
It is launched by shell integration tests through the `STORAGE_TEST_HELPER` path exported by `test/run`. The companion `storage-test-client` executable connects to it using the same wire protocol, and storage-related suites use the pair to validate remote helper interactions.

## Risks
The file explicitly warns that it is not production-quality. It stores all data in memory, processes only one client at a time, and fails fast on many send/receive errors. The protocol implementation is hand-rolled and binary, so mismatches with the real client library can cause silent interoperability issues. The `CRSH_URL` variable is logged but not otherwise used, which could confuse readers expecting network-backed behavior.

## Test/Build Signals
This executable is a direct integration-test dependency. The clearest signals are successful build/link against `ccache_framework`, successful client handshake with the fixed greeting/capabilities, correct semantics for `exists/get/put/remove/info/stop`, and idle-timeout shutdown behavior.
