# Research: sources/cmake/Utilities/cmcurl/lib/transfer.c

## Purpose
Implements curl's generic transfer-layer orchestration. This file bridges protocol handlers, connection filters, progress accounting, retry logic, pause/rate-limit behavior, and client read/write callbacks for ordinary send/receive loops.

## Important APIs/data structures
- Entry points for transfer lifecycle:
  - `Curl_pretransfer()`: resets per-request state and prepares credentials, URL state, cookies, HSTS, wildcard mode, and progress tracking.
  - `Curl_sendrecv()`: core low-level I/O driver for active transfers.
  - `Curl_retry_request()`: decides whether a request should be retried on a fresh connection after a dead reused connection or refused stream.
- Transfer setup helpers:
  - `Curl_xfer_setup_nop()`, `Curl_xfer_setup_send()`, `Curl_xfer_setup_recv()`, `Curl_xfer_setup_sendrecv()`
  - `Curl_xfer_set_shutdown()`
- Response delivery APIs:
  - `Curl_xfer_write_resp()`
  - `Curl_xfer_write_resp_hd()`
  - `Curl_xfer_write_done()`
- Raw I/O wrappers:
  - `Curl_xfer_send()`, `Curl_xfer_recv()`, `Curl_xfer_flush()`, `Curl_xfer_needs_flush()`
  - `Curl_xfer_send_close()`, `Curl_xfer_send_shutdown()`
- Pause/security helpers:
  - `Curl_xfer_is_blocked()`
  - `Curl_xfer_pause_send()`, `Curl_xfer_pause_recv()`
  - `Curl_xfer_is_secure()`
- Central request state comes from `struct Curl_easy`, `struct connectdata`, and `struct SingleRequest`.

## Control flow
`Curl_pretransfer()` runs once before a transfer begins. It validates URL presence, copies a URL out of `CURLU` if needed, resets retry counters and auth state, loads cookies/HSTS/host mappings, initializes progress tracking, derives upload size, and restores user/proxy credentials.

`Curl_sendrecv()` is the runtime driver:
- It first checks `Curl_xfer_is_blocked()` for pause/rate-limit backpressure.
- If receiving is wanted, it enters `sendrecv_dl()`, which borrows a transfer buffer, repeatedly reads response data, honors rate limits, detects EOS, pushes data through `Curl_xfer_write_resp()`, and may mark the multi handle dirty when buffered data remains.
- If sending is wanted, it calls `sendrecv_ul()`, which delegates to `Curl_req_send_more()`.
- It then checks transfer timeouts, validates partial-file conditions when expected sizes do not match bytes read, marks the request done when no further I/O is needed, and updates progress.

`Curl_retry_request()` decides whether to transparently reconnect and rerun the request. It only retries when no response bytes were received and the failure is safe to replay, then duplicates the URL, closes the existing connection, and rewinds the upload reader.

The `Curl_xfer_setup_*()` family configures which socket index carries send/receive traffic and whether headers are expected via the active protocol handler. The `Curl_xfer_write_*()` family either dispatches to protocol-provided response writers or falls back to `Curl_client_write()`.

## Dependencies
- Pulls in broad curl core infrastructure: `urldata.h`, `hostip.h`, `cfilters.h`, `progress.h`, `sendf.h`, `connect.h`, `multiif.h`, `setopt.h`, `headers.h`, `bufref.h`, `url.h`, `http.h`, `hsts.h`, and more.
- Depends on socket/platform headers and signal handling for SIGPIPE suppression on some systems.
- Uses connection filter APIs such as `Curl_conn_send()`, `Curl_conn_recv()`, `Curl_conn_shutdown()`, `Curl_conn_flush()`, and `Curl_conn_needs_flush()`.

## Integration points
- Protocol handlers depend on these routines for common transfer setup and I/O. `tftp.c`, for example, uses `transfer.h` helpers while providing its own protocol-specific state machine.
- Response writing is protocol-extensible through `conn->scheme->run->write_resp` and `write_resp_hd`.
- Multi interface integration appears in `Curl_multi_mark_dirty()` and transfer-buffer borrowing/releasing.
- Reader/writer pause handling integrates with curl's content reader/writer pipeline and progress rate-limit state.

## Risks
- This file is on the hot path for almost every protocol, so behavioral changes propagate widely.
- Retry logic is conservative and tied to byte counters; relaxing it can replay unsafe requests, while tightening it can make dead reused connections visible as user-facing failures.
- The receive loop mixes EOS detection, rate limiting, multiplex semantics, and pause behavior; subtle ordering changes can create stalls, duplicate EOS writes, or stream resets.
- `Curl_pretransfer()` resets a large amount of per-request state. Missing one field can leak state across redirects or handle reuse.
- Shutdown handling is directional and only valid when the transfer is send-only or recv-only; misuse from protocols can violate assumptions asserted in `Curl_xfer_set_shutdown()`.

## Test/build signals
- Contains many trace/logging hooks through `infof()`, `DEBUGF()`, and `CURL_TRC_*`.
- No local `UNITTEST` declarations appear here, so correctness is mainly signaled by broad integration coverage.
- Build depends on core socket support; it hard-errors when `HAVE_SOCKET` is absent.
