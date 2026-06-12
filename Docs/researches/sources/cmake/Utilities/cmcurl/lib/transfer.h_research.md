# Research: sources/cmake/Utilities/cmcurl/lib/transfer.h

## Purpose
Declares curl's generic transfer-management APIs that protocol handlers and core orchestration code use to prepare, run, pause, and finalize data movement.

## Important APIs/data structures
- Utility macro:
  - `Curl_headersep(x)`: identifies valid custom-header separators `:` and `;`.
- Lifecycle and setup:
  - `Curl_init_CONNECT()`
  - `Curl_pretransfer()`
  - `Curl_sendrecv()`
  - `Curl_retry_request()`
- Credential reset helpers:
  - `Curl_reset_userpwd()`
  - `Curl_reset_proxypwd()`
- Response-delivery helpers:
  - `Curl_xfer_write_resp()`
  - `Curl_xfer_write_resp_hd()`
  - `Curl_xfer_write_done()`
  - `Curl_xfer_write_is_paused()`
- I/O direction configuration:
  - `Curl_xfer_setup_nop()`
  - `Curl_xfer_setup_send()`
  - `Curl_xfer_setup_recv()`
  - `Curl_xfer_setup_sendrecv()`
  - `Curl_xfer_set_shutdown()`
- I/O wrappers and state queries:
  - `Curl_xfer_needs_flush()`, `Curl_xfer_flush()`
  - `Curl_xfer_send()`, `Curl_xfer_recv()`
  - `Curl_xfer_send_close()`, `Curl_xfer_send_shutdown()`
  - `Curl_xfer_is_blocked()`, `Curl_xfer_send_is_paused()`, `Curl_xfer_recv_is_paused()`
  - `Curl_xfer_pause_send()`, `Curl_xfer_pause_recv()`
  - `Curl_xfer_is_secure()`
- Conditional metadata helper:
  - `Curl_meets_timecondition()`

## Control flow
This header defines the contract that protocol handlers follow:
- Pre-transfer setup happens before protocol-specific work.
- Protocols configure transfer direction with `Curl_xfer_setup_*()`.
- The generic engine performs send/receive through `Curl_sendrecv()` or lower-level wrappers.
- Protocols can override response writing but otherwise rely on the default client body/header delivery path.
- Finalization happens through `Curl_xfer_write_done()` and protocol-specific done hooks.

## Dependencies
- Expects curl core types such as `struct Curl_easy` and `CURLcode` from the surrounding header graph.
- No compile guard beyond the standard include guard; this is a central header in the transfer subsystem.

## Integration points
- Implemented by `transfer.c`.
- Included by protocol files like `tftp.c`.
- Sits between protocol-specific handlers and the connection-filter / client callback infrastructure.

## Risks
- The API surface mixes low-level I/O wrappers with high-level lifecycle control. Callers must use the right layer; bypassing setup helpers can leave request flags inconsistent.
- Header comments specify ownership and EOS semantics that protocol implementations rely on. Divergence between documentation and implementation would be high impact.

## Test/build signals
- No tests live in the header.
- The breadth of declarations is itself a signal that changes here affect many translation units and must be validated broadly.
