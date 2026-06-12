# Research: sources/cmake/Utilities/cmcurl/lib/smtp.c

## Purpose
Implements libcurl's SMTP protocol handler for connection setup, capability discovery, optional STARTTLS upgrade, SASL authentication, command execution, and message upload. The file owns the SMTP protocol state machine and the message-body end-of-body escaping layer required by SMTP DATA transfers.

## Important APIs/Data Structures
- `smtpstate` enumerates the protocol phases from server greeting through `QUIT`.
- `struct smtp_conn` stores connection-scoped protocol state: `pingpong`, `SASL`, EHLO-derived capability bits, TLS progress, and the EHLO domain string.
- `struct SMTP` stores easy-handle scoped request state: custom command, recipient cursor, RCPT error tracking, and transfer flags.
- `struct cr_eob_ctx` and `cr_eob` implement a `Curl_creader` that escapes `\r\n.\r\n` sequences and appends the final SMTP terminator.
- Exported integration point is `const struct Curl_protocol Curl_protocol_smtp`.

## Control Flow
- `smtp_setup_connection()` allocates per-connection and per-request state and registers it in curl metadata.
- `smtp_connect()` initializes pingpong/SASL helpers, parses URL options and path, enters `SMTP_SERVERGREET`, and starts the connect-phase state machine.
- `smtp_pp_statemachine()` dispatches parsed server responses to phase handlers such as `smtp_state_ehlo_resp()`, `smtp_state_auth_resp()`, `smtp_state_rcpt_resp()`, and `smtp_state_data_resp()`.
- `smtp_do()` parses any custom request and delegates to `smtp_regular_transfer()`, which drives either MAIL/RCPT/DATA upload or command mode such as `VRFY`, `EXPN`, or `HELP`.
- `smtp_done()` handles the post-upload `SMTP_POSTDATA` response, while `smtp_disconnect()` conditionally sends `QUIT`.

## Dependencies
- Uses curl core protocol helpers: `pingpong`, `sendf`, `transfer`, `progress`, `connect`, `select`, and `url`.
- Uses authentication and security support from `curl_sasl.h`, `vtls/vtls.h`, and `cfilters.h`.
- Uses IDN and mailbox helpers from `idn.h`, `curl_gethostname.h`, `escape.h`, and `curlx/strparse.h`.
- MIME upload preparation is compiled in through `mime.h` when MIME support is enabled.

## Integration Points
- Registered through `Curl_protocol_smtp`, so the generic transfer engine calls its `setup_connection`, `connect_it`, `do_it`, `doing`, `done`, pollset, and disconnect hooks.
- Stores protocol state with meta keys `CURL_META_SMTP_EASY` and `CURL_META_SMTP_CONN`, which other curl internals retrieve through `Curl_meta_get()` and `Curl_conn_meta_get()`.
- Delegates SASL mechanism negotiation to curl's generic SASL layer via the `saslsmtp` vtable.
- Adds a content reader with `cr_eob_add()` so uploads integrate into curl's generic reader chain instead of ad hoc socket writes.

## Risks
- SMTP correctness depends on subtle state transitions and capability parsing; malformed multiline responses or unexpected reply ordering can break authentication or STARTTLS flow.
- Mailbox handling mixes permissive behavior with IDN fallback; invalid or non-ASCII addresses may still be sent to the server intentionally, which shifts validation to the peer.
- The end-of-body escaping reader mutates effective upload length and must stay aligned with progress accounting and rewind semantics.
- RCPT failure handling changes behavior when `mail_rcpt_allowfails` is enabled, so partial-delivery semantics depend on caller configuration.

## Test/Build Signals
- Entire file is gated by `#ifndef CURL_DISABLE_SMTP`.
- TLS upgrade path requires `USE_SSL`; otherwise `smtp_perform_upgrade_tls()` returns `CURLE_NOT_BUILT_IN`.
- MIME preparation is conditional on `CURL_DISABLE_MIME`.
- Rich debug traces are present through `CURL_TRC_SMTP` and `infof`, but this file contains no explicit unit-test markers.
