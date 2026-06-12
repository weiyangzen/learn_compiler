# Research: sources/cmake/Utilities/cmcurl/lib/pop3.c

## Purpose
`pop3.c` implements libcurl's POP3 and POP3S protocol handler. It covers connection greeting, capability probing, STLS upgrade, SASL/APOP/USER-PASS authentication, request command selection, multi-line message retrieval, and protocol teardown.

## Important APIs/Data Structures
- `struct POP3` is per-easy/request state: transfer mode, decoded message id, and optional custom request.
- `pop3state` is the connection state machine from greeting through CAPA, TLS upgrade, authentication, command execution, and QUIT.
- `struct pop3_conn` embeds `struct pingpong` plus POP3-specific state like end-of-body tracking, SASL state, APOP timestamp, accepted auth types, and TLS capability flags.
- `struct pop3_cmd` is a static command classification table that decides whether responses are multiline.
- Major protocol hooks are `pop3_setup_connection`, `pop3_connect`, `pop3_do`, `pop3_doing`, `pop3_done`, and `pop3_disconnect`.
- `pop3_write` is the protocol body writer that strips POP3 dot-stuffing and detects the `CRLF.CRLF` end-of-body marker.

## Control Flow
- `pop3_setup_connection` allocates request and connection metadata and stores them with libcurl's meta helpers.
- `pop3_connect` wires the pingpong callbacks, initializes SASL and pingpong state, parses URL auth options, enters `POP3_SERVERGREET`, and runs the async state machine.
- `pop3_statemachine` flushes pending command bytes, reads complete server responses with `Curl_pp_readresp`, and dispatches to handlers based on `pop3state`.
- Greeting and CAPA handling discover APOP timestamps, STARTTLS capability, and SASL mechanisms. If TLS is requested and supported, `pop3_perform_starttls` followed by `pop3_perform_upgrade_tls` upgrades the socket and then reissues `CAPA`.
- Authentication selection in `pop3_perform_authentication` prefers negotiated SASL, falls back to APOP when available, then to USER/PASS cleartext when allowed.
- `pop3_do` decodes the URL path into a message id, decodes any custom request, resets progress, and enters `pop3_regular_transfer`.
- `pop3_perform_command` chooses `LIST`, `RETR`, or a custom POP3 command; response handling in `pop3_state_command_resp` either starts a body transfer or leaves the request as info-only.
- `pop3_write` streams message bodies to the client, removes dot-stuffed bytes, preserves the RFC-required initial CRLF semantics around the terminator, and stops receive once the terminator is found.
- `pop3_disconnect` optionally sends `QUIT` in blocking mode for healthy connections, then tears down pingpong and APOP state.

## Dependencies
- Reuses shared libcurl subsystems: `pingpong`, SASL (`curl_sasl.h`), TLS (`vtls/vtls.h`), progress, transfer setup, URL decoding, and MD5 support for APOP.
- Depends on OS networking headers and general send/receive helpers in `sendf.h`, `connect.h`, `cfilters.h`, and `select.h`.

## Integration Points
- Registered as `Curl_protocol_pop3`, and paired with scheme definitions in `protocol.c` for both `pop3` and `pop3s`.
- Uses `Curl_xfer_setup_recv` to hand off body reception to the generic transfer engine once POP3 command negotiation is complete.
- Shares the generic `pingpong` engine, so POP3 response parsing plugs into a transport abstraction common to IMAP/SMTP/FTP-style protocols.

## Risks
- POP3 body termination is subtle. `pop3_write` must correctly handle terminator fragments across read boundaries and distinguish real terminators from dot-stuffed lines.
- TLS upgrade logic mutates `conn->scheme` to `Curl_scheme_pop3s`; any mismatch between the protocol state and connection filters could leave the connection in an inconsistent reuse state.
- Authentication policy is a three-way mix of URL options, server capability discovery, and compiled features. Regressions here can silently change security posture.
- Custom requests default to multiline behavior for unknown commands, which preserves compatibility but can mis-handle exotic one-line extensions.

## Test/Build Signals
- Entire implementation is excluded by `CURL_DISABLE_POP3`.
- APOP support depends on digest auth being enabled; TLS upgrade depends on `USE_SSL`.
- The file has no direct `UNITTEST` functions, but protocol behavior is externally visible through connect/auth/download flows and through debug state-change logging in verbose debug builds.
