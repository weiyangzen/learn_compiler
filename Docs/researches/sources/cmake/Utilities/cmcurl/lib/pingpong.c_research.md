# Research: sources/cmake/Utilities/cmcurl/lib/pingpong.c

## Purpose
`pingpong.c` provides the generic command/response engine used by text-based protocols such as POP3, IMAP, SMTP, and FTP. It centralizes nonblocking line-oriented sending, response buffering, timeout handling, and multi/blocking state-machine dispatch.

## Important APIs/Data Structures
- `struct pingpong` is defined in the companion header and holds send/receive buffers, response timers, final-line tracking, and protocol callbacks.
- `Curl_pp_statemach` runs a protocol-specific state machine after socket readiness checks and timeout enforcement.
- `Curl_pp_vsendf`/`Curl_pp_sendf` format and send protocol commands with CRLF termination.
- `Curl_pp_readresp` reads response bytes, emits line callbacks, and detects end-of-response using protocol-provided `endofresp`.
- `Curl_pp_flushsend`, `Curl_pp_disconnect`, `Curl_pp_pollset`, `Curl_pp_moredata`, and `Curl_pp_state_timeleft_ms` support integration with libcurl's event loop.

## Control Flow
- `Curl_pp_init` initializes buffers and marks a response as pending.
- `Curl_pp_statemach` computes response timeout, waits for readability or writability as needed, optionally runs progress checks, then calls the protocol's `statemachine` callback when work is possible.
- `Curl_pp_vsendf` builds a command in a dynbuf, appends CRLF, tries an immediate send, and caches unsent bytes in `sendthis/sendleft` for later flushing.
- `Curl_pp_readresp` pulls bytes from the connection into `recvbuf`, scans for newline-delimited response lines, writes those lines through `Curl_client_write(CLIENTWRITE_INFO)`, and marks the final line plus any overflow once `endofresp` says the response is complete.
- `Curl_pp_flushsend` retries partial writes until either blocked or fully flushed, then resets response timing for the newly completed command send.
- `Curl_pp_disconnect` frees dynbuf state and zeroes the structure.

## Dependencies
- Core libcurl networking and event helpers from `cfilters.h`, `connect.h`, `multiif.h`, `select.h`, `sendf.h`, and `progress.h`.
- The protocol implementation must supply `statemachine` and `endofresp` callbacks through `PINGPONG_SETUP`.

## Integration Points
- POP3, IMAP, SMTP, and FTP embed `struct pingpong` inside their per-connection state.
- Transfer progress and timeout accounting feed through `Curl_pgrs_now`, `Curl_pgrsCheck`, and `Curl_timeleft_ms`.
- The helper presents response lines as informational client output, letting protocol layers share consistent tracing and callback behavior.

## Risks
- The abstraction assumes response framing is line-oriented and that a protocol-specific `endofresp` can correctly classify the terminating line. A wrong callback produces stuck reads or truncated responses.
- `Curl_pp_readresp` preserves overflow and final-line fragments inside a shared buffer; protocol handlers that mis-handle `nfinal` or `overflow` can corrupt subsequent parsing.
- Partial send handling depends on correct interaction between `Curl_conn_send` semantics and `sendleft` bookkeeping.

## Test/Build Signals
- Compiled only when at least one ping-pong-style protocol is enabled (`USE_PINGPONG`).
- Behavior is exercised indirectly through multiple protocol implementations rather than through `UNITTEST` hooks.
- Timeout and event-loop correctness are visible through shared protocol failures, so regressions have broad blast radius.
