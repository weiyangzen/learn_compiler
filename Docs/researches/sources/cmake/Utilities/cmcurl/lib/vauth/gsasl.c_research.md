# Research: sources/cmake/Utilities/cmcurl/lib/vauth/gsasl.c

## Purpose
This file is a thin adapter from libcurl's auth layer to GNU SASL. It provides capability probing, session startup, token stepping, and cleanup for SASL mechanisms handled by libgsasl, such as the SCRAM family hinted by the file comment.

## Important APIs and Data Structures
- `Curl_auth_gsasl_is_supported`: initializes a `Gsasl` context and attempts `gsasl_client_start` for the requested mechanism.
- `Curl_auth_gsasl_start`: loads username and password into the active GSASL client session.
- `Curl_auth_gsasl_token`: advances the mechanism by calling `gsasl_step` on an incoming challenge and returning the generated response token.
- `Curl_auth_gsasl_cleanup`: finishes the GSASL session and destroys the library context.
- `struct gsasldata` is defined in `vauth.h` and contains `Gsasl *ctx` plus `Gsasl_session *client`.

## Control Flow
The expected sequence is `Curl_auth_gsasl_is_supported` to allocate and start a mechanism-specific client, `Curl_auth_gsasl_start` to seed `AUTHID` and `PASSWORD` properties, repeated `Curl_auth_gsasl_token` calls to exchange SASL tokens, and `Curl_auth_gsasl_cleanup` at teardown.

The adapter does very little policy itself. It largely forwards library errors upward, using `failf` for diagnostics and `bufref` ownership transfer for token payloads.

## Dependencies
- `vauth/vauth.h` for exported interfaces and `struct gsasldata`.
- `curl_trc.h` for diagnostics.
- External `gsasl.h` and libgsasl runtime functions.
- Version-specific compile guards around `gsasl_property_set` return checking for `GSASL_VERSION_NUMBER >= 0x010b00`.

## Integration Points
- `vauth.c` provides connection-scoped storage via `Curl_auth_gsasl_get`.
- `version.c` advertises GSASL in both the human-readable version string and `curl_version_info` feature list when built with `USE_GSASL`.
- SASL-capable protocol code can treat this as a stateful token machine layered behind `bufref`.

## Risks
- `Curl_auth_gsasl_is_supported` allocates persistent GSASL state as part of probing, so callers must clean it up even when they only wanted a support check.
- The code assumes the caller sequences support check and property setup correctly; there is no local guard against calling `Curl_auth_gsasl_start` on an uninitialized `client`.
- Errors from property setting are treated as out-of-memory style failures, which is pragmatic but collapses some library-specific error detail.

## Test and Build Signals
- Entire file is excluded unless `USE_GSASL` is defined.
- Runtime diagnostics are explicit on initialization, property, and step failures.
- The small adapter surface means most behavioral confidence comes from integration tests that run complete SASL handshakes through supported protocols.
