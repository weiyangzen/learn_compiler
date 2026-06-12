# Research: sources/distcc/src/auth_distccd.c

## Purpose
`auth_distccd.c` implements the server side of distccd's optional GSS-API authentication, including credential acquisition, secure-context acceptance, optional blacklist/whitelist enforcement, and final access notification to clients.

## Important APIs/Data Structures
- `dcc_gssapi_check_client(...)`: top-level server entry point for authenticating a connecting client.
- `dcc_gssapi_accept_secure_context(...)`: performs the token loop around `gss_accept_sec_context()` and extracts the authenticated principal name.
- `dcc_gssapi_acquire_credentials()` / `dcc_gssapi_release_credentials()`: manage daemon-wide acceptor credentials.
- `dcc_gssapi_obtain_list()` / `dcc_gssapi_free_list()`: read, sort, and free whitelist or blacklist entries.
- Internal policy helpers: `dcc_gssapi_check_list`, `dcc_gssapi_bin_search`, `dcc_gssapi_notify_client`, and `dcc_gssapi_compare_strings`.
- Global state includes `creds`, `distccd_ctx_handle`, `list`, and `list_count`.

## Control Flow
On each authenticated connection, `dcc_gssapi_check_client()` accepts the secure context, validates returned GSS flags, and either checks the authenticated principal against the configured list or immediately notifies the client of success. Context acceptance begins with a one-byte handshake, then loops over inbound and outbound GSS tokens until the context is complete, finally converting the internal name to a display string for policy checks. Startup paths use `dcc_gssapi_acquire_credentials()` and optionally `dcc_gssapi_obtain_list()` once per daemon lifetime.

## Dependencies
The file depends on GSS-API, `auth_common.c` helpers, daemon options from `dopt.h`, low-level I/O helpers, and the configured environment variable `DISTCCD_PRINCIPAL`. It also relies on `getline`, `qsort`, and plain file I/O for access-list handling.

## Integration Points
`daemon.c` activates credential and list setup before the server starts accepting jobs. Job-serving code can invoke `dcc_gssapi_check_client()` before allowing compilation work. Option parsing in `dopt.c` controls whether authentication, blacklist, or whitelist behavior is enabled.

## Risks
This file uses global mutable state for credentials, secure context, and access lists, so prefork or multi-process behavior depends on careful startup ordering. Principal-list matching truncates the Kerberos realm at `'@'`, which is intentional but means policy is keyed on short names. `MAX_NAME_LENGTH` is defined but not enforced, and there are some cleanup paths where partially initialized GSS objects are only loosely managed.

## Test/Build Signals
Build success requires GSS support plus daemon option plumbing. Runtime signals include successful credential acquisition for `DISTCCD_PRINCIPAL`, handshake logs, authenticated principal logs, and explicit grant or deny notifications based on the configured list file.
