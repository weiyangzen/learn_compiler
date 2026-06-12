# Research: sources/cmake/Utilities/cmcurl/lib/vauth/spnego_gssapi.c

## Purpose
This file implements SPNEGO / Negotiate authentication on top of a generic GSS-API library. It manages multi-step token exchange, optional channel binding data, and final base64 encoding of the outbound token.

## Important APIs and Data Structures
- `Curl_auth_is_spnego_supported`: compile-time capability probe that returns `TRUE`.
- `Curl_auth_decode_spnego_message`: decodes an incoming base64 challenge, initializes or advances the GSS context, and stores the resulting output token.
- `Curl_auth_create_spnego_message`: base64-encodes the stored GSS output token for transport.
- `Curl_auth_cleanup_spnego`: deletes the GSS context, releases the stored output token and SPN, and resets behavioral flags.
- `struct negotiatedata` from `vauth.h` contains `status`, `context`, `spn`, `output_token`, optional `channel_binding_data`, and several boolean flags such as `noauthpersist` and `havenegdata`.

## Control Flow
The decode function is the main state machine. If the prior context already completed and the server still challenged again, the code treats that as authentication failure and resets state. Otherwise it lazily imports the SPN, optionally base64-decodes a server token, optionally prepares channel bindings from `nego->channel_binding_data`, and calls `Curl_gss_init_sec_context` with the SPNEGO mechanism OID. The newly produced GSS token replaces any previous token in `nego->output_token`.

`Curl_auth_create_spnego_message` is intentionally separate: it only base64-encodes the stored token, and on failure it releases that token to avoid stale buffer reuse.

## Dependencies
- `vauth/vauth.h` for exported API and state definition.
- `curlx/base64.h` for challenge decoding and response encoding.
- `curl_gssapi.h` for GSS wrapper helpers, mechanism OID, and error logging.
- `curl_trc.h` for diagnostics.
- System GSS-API library support.

## Integration Points
- `vauth.c` stores `struct negotiatedata` on the connection, with separate origin and proxy keys.
- Channel binding data is not produced here; a TLS layer or higher auth coordinator must populate `nego->channel_binding_data` before decode if it wants bound tokens.
- `version.c` advertises SPNEGO, GSS-API, and possibly Kerberos features independently, so runtime feature queries reflect this backend's presence.

## Risks
- The function interprets a post-completion re-challenge as login denial. That is reasonable for normal SPNEGO, but broken servers can force a hard failure.
- Channel binding behavior depends on `GSS_C_CHANNEL_BOUND_FLAG` support and external population of the dynamic buffer.
- The file stores the raw output token between decode and create calls, so misuse of sequencing or cleanup can leak context-sensitive data.

## Test and Build Signals
- Compiled only when both `HAVE_GSSAPI` and `USE_SPNEGO` are defined.
- Apple-specific warning suppression indicates system-header compatibility concerns similar to the Kerberos GSS backend.
- Multi-round token exchange and channel-binding branches are the main integration-test targets.
