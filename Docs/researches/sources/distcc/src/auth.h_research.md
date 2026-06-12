# Research: sources/distcc/src/auth.h

## Purpose
`auth.h` defines the GSS-API authentication surface shared between the distcc client and distccd daemon when Kerberos-style mutual authentication is enabled.

## Important APIs/Data Structures
- Handshake/status constants: `HANDSHAKE`, `ACCESS`, and `NO_ACCESS`.
- Credential lifecycle: `dcc_gssapi_acquire_credentials()`, `dcc_gssapi_release_credentials()`.
- Access-list lifecycle: `dcc_gssapi_obtain_list()`, `dcc_gssapi_free_list()`.
- Session entry points: `dcc_gssapi_check_client(...)` on the server and `dcc_gssapi_perform_requested_security(...)` on the client.
- Shared helpers: `dcc_gssapi_status_to_log`, `dcc_gssapi_cleanup`, `dcc_gssapi_compare_flags`, `dcc_gssapi_delete_ctx`, `send_token`, and `recv_token`.

## Control Flow
The header itself has no executable logic; it defines the contract that `auth_common.c`, `auth_distcc.c`, and `auth_distccd.c` implement around handshake, token exchange, context establishment, and policy notifications.

## Dependencies
It directly includes `<gssapi/gssapi.h>` and forward-declares `struct dcc_hostdef`, so it is tightly tied to builds with `HAVE_GSSAPI`.

## Integration Points
The client path uses these declarations from `compile`/remote-connect code, while the daemon path uses them from startup, accept-loop, and service-job code. Option parsing in `dopt.c` and startup logic in `daemon.c` determine whether these APIs are actually activated.

## Risks
This interface is feature-gated and security-sensitive. Any mismatch between the client and server implementations of the handshake bytes, token framing, or flag expectations will fail authentication. Because it exposes raw GSS buffer types, callers also inherit strict cleanup obligations.

## Test/Build Signals
Build success requires GSS headers and libraries. Runtime signals include explicit authentication logs, handshake byte exchange, and principal/list-policy outcomes on both client and daemon paths.
