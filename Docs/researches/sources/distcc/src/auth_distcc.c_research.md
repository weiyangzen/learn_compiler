# Research: sources/distcc/src/auth_distcc.c

## Purpose
`auth_distcc.c` implements the client side of distcc's optional GSS-API mutual-authentication flow.

## Important APIs/Data Structures
- `dcc_gssapi_perform_requested_security(...)`: public client entry point; requests mutual authentication plus replay and sequence protection.
- `dcc_gssapi_establish_secure_context(...)`: internal loop around `gss_init_sec_context()`.
- `dcc_gssapi_send_handshake(...)`: probes whether the server is speaking the authentication protocol.
- `dcc_gssapi_recv_notification(...)`: waits for final access approval from the daemon.
- Global `distcc_ctx_handle`: retained secure-context handle for the client process.

## Control Flow
The public entry point builds the requested flag set, establishes the secure context, verifies returned flags, waits for the daemon's final `ACCESS` byte, and logs success. Context establishment resolves the peer host name from the socket unless the host definition already carries `auth_name`, constructs a principal string using `DISTCC_PRINCIPAL` or a default host-based form, imports that name into GSS, performs a one-byte handshake, and then loops over `gss_init_sec_context()` sending and receiving framed tokens until completion.

## Dependencies
The file depends on `auth_common.c` helpers, socket APIs such as `getpeername()` and `gethostbyaddr()`, the host-definition structure, distcc tracing and exit codes, and the `DISTCC_PRINCIPAL` environment variable.

## Integration Points
This module is used after a network connection is established but before normal distcc RPC begins. It bridges host-list configuration (`auth_name`), low-level client networking, and the shared GSS helper layer.

## Risks
The implementation trusts reverse DNS unless `auth_name` is explicitly provided, so naming behavior can differ by network environment. Handshake and notification reads use a fixed one-second timeout, which can be brittle on slow or loaded links. Principal construction is format-sensitive, and the chosen GSS name type must match the server's expectations or authentication will fail even when credentials are valid.

## Test/Build Signals
Build success requires `HAVE_GSSAPI` and the surrounding socket APIs. Useful runtime signals are log lines for handshake send/receive, host-name resolution, successful principal authentication, and explicit access-denied or timeout failures before compilation starts.
