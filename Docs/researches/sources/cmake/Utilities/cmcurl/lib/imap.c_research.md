# Research: sources/cmake/Utilities/cmcurl/lib/imap.c

## Purpose
`imap.c` is the libcurl IMAP protocol implementation for connection setup, authentication, mailbox selection, listing, search, fetch, append/upload, and logout. It owns the IMAP state machine and maps curl's generic protocol hooks onto IMAP commands and response parsing.

## Important APIs and Data Structures
- `struct imap_conn` is the per-connection state holder. It wraps `struct pingpong`, `struct SASL`, a command `dynbuf`, selected mailbox cache, response tag tracking, capability/auth flags, TLS state, and parsed `UIDVALIDITY`.
- `struct IMAP` is the per-easy-handle request state. It stores the parsed mailbox, UID, mail index, section, partial fetch range, query, custom request, and requested `UIDVALIDITY`.
- `imapstate` enumerates the protocol states: greeting, capability, STARTTLS, auth, login, list/select/fetch/append/search, logout, and stop.
- `imap_sendf()` builds tagged IMAP commands and sends them through `Curl_pp_vsendf()`.
- `imap_endofresp()` classifies tagged, untagged, and continuation responses for the pingpong layer.
- `imap_pp_statemachine()`, `imap_multi_statemach()`, and `imap_block_statemach()` drive the protocol state transitions.
- `Curl_protocol_imap` exports the protocol vtable used by the wider curl transfer engine.

## Control Flow
- Connection setup starts in `imap_setup_connection()`, which allocates `imap_conn` and `IMAP`, initializes pingpong/SASL state, and registers metadata destructors.
- `imap_connect()` parses URL auth options, seeds the response tag with `*`, enters `IMAP_SERVERGREET`, and starts the connect-phase state machine.
- Greeting handling triggers `CAPABILITY`; capability parsing updates `STARTTLS`, `LOGINDISABLED`, `SASL-IR`, and SASL mechanism flags, then either upgrades TLS or starts authentication.
- Authentication flows through SASL callbacks (`imap_perform_authenticate`, `imap_continue_authenticate`, `imap_cancel_authenticate`) or falls back to cleartext `LOGIN` if allowed.
- The DO phase starts in `imap_do()`, which parses the IMAP URL path and optional custom request, then `imap_regular_transfer()` dispatches to `imap_perform()`.
- `imap_perform()` reuses the selected mailbox when possible; otherwise it sends `APPEND`, custom/list, `FETCH`, `SEARCH`, or `SELECT` first.
- Response handlers are state-specific: `imap_state_select_resp()` caches mailbox/UIDVALIDITY and chains into fetch/search/list, `imap_state_fetch_resp()` parses IMAP literals and arms a body receive transfer, and `imap_state_append_resp()` arms upload once the server sends continuation.
- `imap_done()` performs post-transfer protocol cleanup, including the final `FETCH` response or terminating `APPEND` with an empty line before waiting for the tagged completion response.
- `imap_disconnect()` sends `LOGOUT` only when the connection is still protocol-healthy and there is no pending pingpong flush.

## Dependencies
- Protocol machinery depends heavily on `pingpong.h`, `sendf.h`, `transfer.h`, `progress.h`, and `connect.h`.
- Authentication is delegated to `curl_sasl.h` and the file-local `saslimap` descriptor.
- TLS upgrade depends on `vtls/vtls.h`, `cfilters.h`, and `Curl_ssl_cfilter_add()`/`Curl_conn_connect()`.
- URL parsing relies on `url.h`, `escape.h`, `curlx/strparse.h`, and `curlx/strcopy.h`.
- MIME append support depends on `mime.h` and the client reader APIs to stream uploads.

## Integration Points
- `imap.c` is the sole implementation behind `Curl_protocol_imap` declared in `imap.h`.
- It stores per-easy and per-connection protocol state via the meta keys `CURL_META_IMAP_EASY` and `CURL_META_IMAP_CONN`.
- It integrates with curl's generic transfer layer by calling `Curl_xfer_setup_recv()`, `Curl_xfer_setup_send()`, `Curl_xfer_setup_nop()`, and progress helpers.
- It integrates with MIME uploads by preparing headers and installing a MIME client reader before `APPEND`.
- Custom requests are supported, but routed through the LIST/search-style response path unless they become literal-bearing fetches.

## Risks
- Response parsing is state-sensitive and permissive in a few places, especially `SELECT` untagged handling and custom request handling; protocol edge cases can misclassify server output.
- Literal handling in fetch/list paths mixes buffered overflow data with live transfer setup, so incorrect size parsing would corrupt body framing.
- URL parsing rejects unknown IMAP path parameters, which is safe but makes extension support narrow.
- Authentication fallback logic can silently switch from SASL to cleartext `LOGIN` when capabilities and preferences permit it.
- Mailbox reuse is keyed to cached mailbox and optional `UIDVALIDITY`; stale server-side state outside those checks could still surprise later operations.

## Test/Build Signals
- The whole file is compiled out under `CURL_DISABLE_IMAP`.
- TLS upgrade code is gated by `USE_SSL`.
- MIME append behavior is gated by `CURL_DISABLE_MIME`.
- The file declares a full `Curl_protocol_imap` vtable, so successful compilation is a direct protocol registration signal.
- Numerous debug/info traces (`infof`, `DEBUGF`) suggest runtime observability is expected for protocol debugging, but no in-file unit test annotations are present.
