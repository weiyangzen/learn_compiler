# Research: sources/cmake/Utilities/cmcurl/lib/gopher.c

## Purpose
Implements curl’s Gopher and Gophers protocol handlers. The protocol is intentionally simple: build a selector from the URL path/query, send it on the primary socket, terminate with CRLF, and switch the transfer into receive mode.

## Important APIs/Data Structures
- `gopher_do(struct Curl_easy *data, bool *done)`: main request sender.
- `gopher_connect()` and `gopher_connecting()` under `USE_SSL`: minimal hooks for TLS-enabled `gophers://`.
- Protocol handlers:
  - `Curl_protocol_gopher`
  - `Curl_protocol_gophers`

## Control Flow
- `gopher_do()`:
  - marks the operation done immediately from the protocol scheduler perspective,
  - combines path and optional query into a temporary `gopherpath`,
  - converts degenerate `/` and `/1` selectors into an empty request,
  - otherwise drops the leading slash and item-type character, URL-decodes the remainder, and treats that as the selector payload,
  - sends the selector in a loop with `Curl_xfer_send()`,
  - mirrors sent request bytes to `CLIENTWRITE_HEADER`,
  - waits for socket writability between partial sends to avoid tight busy loops,
  - sends terminating `"\r\n"`,
  - switches the transfer to `Curl_xfer_setup_recv()` for response reading.
- `gopher_connect()` for SSL is a no-op connect hook returning success.
- `gopher_connecting()` completes the underlying connection via `Curl_conn_connect()` and closes the connection on TLS failure.
- The protocol tables wire these functions into curl’s protocol dispatch and leave most optional hooks null.

## Dependencies
- `urldata.h`, `transfer.h`, `sendf.h`, `cfilters.h`, `connect.h`, `select.h`, `url.h`, `escape.h`
- `USE_SSL` builds add TLS-related connection continuation.
- `CURL_DISABLE_GOPHER` removes the whole implementation.

## Integration Points
- The generic transfer engine invokes `Curl_protocol_gopher` or `Curl_protocol_gophers` based on scheme.
- Uses common send/receive setup and connection abstractions rather than bespoke socket code.
- Request bytes being written as `CLIENTWRITE_HEADER` means verbose/debug consumers can inspect the selector sent.

## Risks
- The send loop contains an explicit comment that it is more blocking than ideal and should eventually be split into staged do/doing pieces; this is a maintainability and responsiveness concern.
- Gopher selector derivation assumes the path includes an item-type prefix after the leading slash; malformed URLs could lead to surprising empty selectors or decode failures.
- Header mirroring of outgoing selector bytes is unusual and could surprise consumers that interpret headers semantically.

## Test/Build Signals
- Build signal is straightforward through `CURL_DISABLE_GOPHER` and `USE_SSL`.
- Useful runtime tests include:
  - root selector requests
  - URL-decoded selectors
  - partial-send behavior
  - `gophers://` TLS connection setup
