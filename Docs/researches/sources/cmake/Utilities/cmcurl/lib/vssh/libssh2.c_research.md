# Research: sources/cmake/Utilities/cmcurl/lib/vssh/libssh2.c

## Purpose

This file implements cmcurl's SSH transport on top of `libssh2`, covering both `scp://` and `sftp://`. It handles connection establishment, known-host and fingerprint checks, multiple authentication strategies, directory and file operations, HTTPS-proxied SSH transport, and the libssh2-specific nonblocking state machine used by libcurl's multi interface.

## Important APIs and Data Structures

- `struct ssh_conn` is the main per-connection object for the libssh2 build. It owns the `LIBSSH2_SESSION`, SCP channel, SFTP session/handle, known-host database, agent state, auth material, quote buffers, and `sshstate`.
- `struct SSHPROTO` stores per-request data such as readdir buffers, decoded remote path, SFTP quote attributes, and listing scratch fields.
- Error normalization helpers include `sftp_libssh2_error_to_CURLE()` and `libssh2_session_error_to_CURLE()`, which map backend-specific errors into libcurl `CURLE_*` codes.
- `ssh_check_fingerprint()`, `ssh_knownhost()`, and `ssh_force_knownhost_key_type()` form the host-verification path, including `ssh_keyfunc` callback support and known-host type selection.
- `ssh_statemachine()` is the main dispatcher across connection, authentication, SFTP/SCP transfer, quote, and teardown states.
- `ssh_tls_recv()` and `ssh_tls_send()` are integration shims for running libssh2 over an HTTPS proxy TLS tunnel by temporarily swapping libcurl's underlying send/recv callbacks back in.

## Control Flow

1. `ssh_setup_connection()` allocates the per-connection and per-easy SSH objects, initializes dynamic directory-listing buffers, and stores both objects in libcurl metadata.
2. `ssh_connect()` creates a `LIBSSH2_SESSION` with custom allocators, optionally enables read timeouts and compression, initializes known-host storage, installs TLS callback shims for HTTPS proxies, switches connection send/recv hooks to SCP or SFTP adapters, and enters `SSH_INIT`.
3. `ssh_multi_statemach()` repeatedly runs `ssh_statemachine()` until the state machine stops, errors, or returns `LIBSSH2_ERROR_EAGAIN`; `ssh_block2waitfor()` converts libssh2 block directions into libcurl poll flags.
4. The connect state machine runs `SSH_INIT -> SSH_S_STARTUP -> SSH_HOSTKEY -> SSH_AUTHLIST`, then tries authentication in a layered sequence: public key file, password, hostbased placeholder, agent, keyboard-interactive, and final auth completion.
5. On successful authentication, SFTP transfers continue through `SSH_SFTP_INIT` and `SSH_SFTP_REALPATH` to establish the SFTP subsystem and discover the remote home directory.
6. The DO phase starts in `SSH_SCP_TRANS_INIT` for SCP or `SSH_SFTP_QUOTE_INIT` for SFTP. The SFTP path then executes quote commands and metadata operations before branching into uploads, downloads, create-dirs logic, or readdir enumeration.
7. Data movement uses `scp_send()` / `scp_recv()` over `LIBSSH2_CHANNEL` and `sftp_send()` / `sftp_recv()` over `LIBSSH2_SFTP_HANDLE`, propagating `CURLE_AGAIN` when libssh2 reports `EAGAIN`.
8. Completion and disconnect paths drive the state machine through SCP EOF/close states or SFTP close/shutdown states, then free the session and close the connection. `ssh_attach()` rebinds the libssh2 session's abstract pointer when a reused connection is attached to a different easy handle.

## Dependencies

- Compile-time gated by `USE_LIBSSH2`, with a minimum supported libssh2 version of 1.2.8 enforced in `ssh.h`.
- Depends on core cmcurl internals including `urldata.h`, `connect.h`, `cfilters.h`, `progress.h`, `transfer.h`, `select.h`, `curl_trc.h`, `curlx/base64.h`, `curlx/fopen.h`, and `vssh/vssh.h`.
- Uses libssh2 APIs for session setup, auth methods, ssh-agent integration, known-host parsing, SCP channels, SFTP operations, block-direction polling, and proxy callback registration.
- Integrates with libcurl's generic connection I/O layer through `Curl_conn_send()`, `Curl_conn_recv()`, `Curl_pollset_change()`, and progress/timing helpers.

## Integration Points

- Exports `Curl_ssh_init()`, `Curl_ssh_cleanup()`, `Curl_ssh_version()`, and the protocol handlers `Curl_protocol_scp` and `Curl_protocol_sftp`, making this file a full SSH backend implementation for cmcurl.
- Uses metadata keys `CURL_META_SSH_CONN` and `CURL_META_SSH_EASY` declared in `ssh.h` to attach backend state to shared libcurl objects.
- Shares enums, state names, and per-connection/per-request structures from `ssh.h`, and uses `Curl_getworkingpath()`, `Curl_get_pathname()`, and `Curl_ssh_range()` from `vssh.c`.
- Handles HTTPS proxy tunneling by wrapping the connection's existing TLS transport rather than bypassing libcurl's filter stack, which is a key integration point with the broader VTLS/cfilter architecture.
- `ssh_attach()` is specifically about connection reuse inside libcurl: it rewrites the libssh2 abstract pointer so later callbacks reference the currently active easy handle.

## Risks

- This is a very large, multi-role file. Host verification, authentication, quote execution, transfer semantics, proxy integration, and cleanup all coexist in one state machine, which increases regression risk from localized edits.
- The backend must carefully preserve libssh2 `EAGAIN` semantics. Missing a call to `ssh_block2waitfor()` or mis-handling a partial transfer would break multi-interface fairness or stall transfers.
- HTTPS proxy support depends on callback indirection and temporary send/recv swapping. That path is subtle and easy to break during refactors, especially across libssh2 API-version conditionals.
- Connection reuse requires `ssh_attach()` to keep libssh2 callbacks pointed at the current easy handle. If that invariant breaks, callbacks could dereference stale request state.
- Authentication order and capability checks are distributed across several states and string matches on `authlist`. Server differences or new auth combinations can expose corner cases.

## Test and Build Signals

- Build-time checks in `ssh.h` reject unsupported libssh2 versions and ensure only one SSH backend is compiled.
- `Curl_ssh_version()` reports `libssh2/<version>`, and `ssh_connect()` can log the active crypto backend on newer libssh2 builds.
- Verbose traces from `Curl_ssh_set_state()` plus `CURL_TRC_SSH()` around state-machine, DO, and disconnect paths are the main observability mechanism for nonblocking progression.
- Distinct runtime failures are surfaced with normalized messages and `CURLE_*` values, including host-key verification failures, login denial, remote file absence, quota/disk errors, and timeout handling.
- Correct protocol integration is signaled by the populated `Curl_protocol_scp` / `Curl_protocol_sftp` handler tables, including `ssh_attach()` for reused connections and `ssh_pollset()` for event-loop participation.
