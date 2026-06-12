# Research: sources/cmake/Utilities/cmcurl/lib/curl_sasl.c
## Purpose
Implements curl's generic SASL negotiation engine for IMAP, SMTP, POP3, and OpenLDAP-backed LDAP. It selects an authentication mechanism, builds initial and continuation messages, manages a SASL state machine, and emits diagnostics when negotiation cannot proceed.

## Important APIs/Data Structures
Primary exported APIs are `Curl_sasl_decode_mech()`, `Curl_sasl_parse_url_auth_option()`, `Curl_sasl_init()`, `Curl_sasl_can_authenticate()`, `Curl_sasl_start()`, `Curl_sasl_continue()`, and `Curl_sasl_is_blocked()`. Core data structures are `struct SASL` and `struct SASLproto` from the header, while `struct sasl_ctx` is a local selection workspace holding chosen mechanism, states, response buffer, and errors.

## Control Flow
Initialization seeds mechanism preferences from protocol defaults and `httpauth` settings. `Curl_sasl_start()` intersects offered and preferred mechanisms, then runs chooser helpers in descending-security order to select EXTERNAL, GSSAPI, GSASL SCRAM, DIGEST/CRAM, NTLM, OAuth, PLAIN, or LOGIN. `Curl_sasl_continue()` drives a state machine over server continuation codes, decoding server data when needed, creating the next client token, optionally canceling failed dialogs, and transitioning to `SASL_FINAL` or `SASL_STOP`.

## Dependencies
The file depends on `urldata.h`, `curlx/base64.h`, `vauth/vauth.h`, `cfilters.h`, `curl_sasl.h`, and `curl_trc.h`. Optional mechanism support further depends on Kerberos/GSSAPI, GSASL, NTLM, digest auth, and bearer-token configuration.

## Integration Points
Protocol-specific SASL users provide a `SASLproto` vtable with callbacks for sending auth commands, continuations, canceling auth, and extracting server challenge text. This file is therefore a reusable engine sitting between generic auth helpers in `vauth` and protocol-specific wire syntax in POP3/IMAP/SMTP/LDAP code.

## Risks
Mechanism selection is feature- and credential-sensitive, so behavior changes materially across builds and runtime configuration. The state machine mixes several protocol families and auth schemes, which raises the cost of subtle transition bugs. Base64 handling, empty-response conventions, and cancel/retry fallback are also easy places for interoperability regressions.

## Test/Build Signals
Compilation is enabled only when at least one SASL-using protocol is built. The file contains rich debug/verbose diagnostics, including explicit reporting when offered mechanisms are unavailable, unconfigured, or unsupported by platform libraries. Mechanism ordering, forced initial responses, continuation-code handling, and cancel/fallback behavior are all strong regression targets.
