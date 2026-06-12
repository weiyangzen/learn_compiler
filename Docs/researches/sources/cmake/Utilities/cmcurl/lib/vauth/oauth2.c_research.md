# Research: sources/cmake/Utilities/cmcurl/lib/vauth/oauth2.c

## Purpose
This file generates SASL OAuth 2.0 bearer payloads for mail and LDAP-style protocols. It does not implement token acquisition or refresh; it only formats already available bearer tokens into the wire syntax expected by OAuth SASL mechanisms.

## Important APIs and Data Structures
- `Curl_auth_create_oauth_bearer_message`: builds the RFC 6749 style message with `host`, optional `port`, and `auth=Bearer ...`.
- `Curl_auth_create_xoauth_bearer_message`: builds the simpler XOAUTH2-style `user=...` plus bearer token payload.
- Both functions return their result through `struct bufref` and allocate with `curl_maprintf`.
- No local structs are defined; this is a pure formatter module.

## Control Flow
The logic is straightforward. `Curl_auth_create_oauth_bearer_message` selects one of two format strings depending on whether the port is omitted or equal to 80, then hands ownership of the assembled string to the caller. `Curl_auth_create_xoauth_bearer_message` always uses one fixed format string.

## Dependencies
- `vauth/vauth.h` for `bufref`-based API declarations and memory ownership conventions.
- General curl string allocation helpers from the surrounding build.
- The file is only compiled when at least one consuming protocol family is enabled: IMAP, SMTP, POP3, or OpenLDAP LDAP.

## Integration Points
- SASL-capable protocol code can call these helpers immediately before base64-encoding and sending client auth payloads.
- `vauth.h` publishes both functions as generic auth helpers for non-HTTP protocols.

## Risks
- Inputs are interpolated directly into SASL payloads with no escaping layer, so callers must pass already valid OAuth identities and bearer strings.
- Port omission rules are hard-coded to treat `0` and `80` identically; that matches the local comment but may not fit every non-HTTP service convention.
- This file assumes the bearer token is already valid and current; any refresh/expiry behavior lives elsewhere.

## Test and Build Signals
- Build gating is explicit in the preprocessor condition that checks protocol enablement.
- Failure modes are limited to allocation failure, making this a low-risk module whose correctness is mostly string-format regression testing.
