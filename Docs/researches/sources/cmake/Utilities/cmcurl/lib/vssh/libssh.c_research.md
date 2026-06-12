# Research: sources/cmake/Utilities/cmcurl/lib/vssh/libssh.c

## Purpose

This file implements cmcurl's `scp://` and `sftp://` protocol backend on top of `libssh`. It owns the backend-specific connection setup, host verification, authentication fallback chain, SCP/SFTP transfer execution, and the nonblocking SSH state machine that drives both connect-time and transfer-time behavior.

## Important APIs and Data Structures

- `struct ssh_conn` from `vssh/ssh.h` is the core per-connection state container. In the `USE_LIBSSH` variant it holds the `ssh_session`, `ssh_scp`, `sftp_session`, `sftp_file`, `sftp_dir`, auth flags, async read/write state, quote bookkeeping, and the current `sshstate`.
- `struct SSHPROTO` carries per-easy-handle request state such as the decoded path, directory listing buffers, and quote/readdir scratch data.
- `myssh_is_known()` performs host key validation. It supports explicit MD5 pinning, known-host file lookup, and the libcurl `ssh_keyfunc` callback path.
- `myssh_statemachine()` is the main dispatcher. It advances the `sshstate` enum through session startup, host key checks, authentication, SFTP initialization, quote commands, transfers, and shutdown.
- `myssh_connect()`, `myssh_do_it()`, `scp_done()`, `sftp_done()`, `scp_disconnect()`, and `sftp_disconnect()` are the protocol-lifecycle entry points exposed through `Curl_protocol_scp` and `Curl_protocol_sftp`.
- `scp_send()` / `scp_recv()` and `sftp_send()` / `sftp_recv()` are the data-path adapters that convert libssh I/O semantics into libcurl `Curl_send` / `Curl_recv` callbacks.

## Control Flow

1. `myssh_setup_connection()` allocates `ssh_conn` and `SSHPROTO`, initializes dynamic buffers, and stores them in connection/easy metadata via `Curl_conn_meta_set()` and `Curl_meta_set()`.
2. `myssh_connect()` creates a `ssh_session`, applies host/user/port/compression/known-host options, imports the optional public key, switches the connection's send/recv hooks to SCP or SFTP handlers, then enters `SSH_INIT`.
3. `myssh_multi_statemach()` repeatedly calls `myssh_statemachine()` until the backend reaches `SSH_STOP`, errors, or would block. `myssh_block2waitfor()` translates libssh poll directions into libcurl request I/O flags.
4. The connect path proceeds through `SSH_S_STARTUP`, `SSH_HOSTKEY`, `SSH_AUTHLIST`, then an authentication cascade: public key, GSSAPI, keyboard-interactive, and finally password, depending on server capabilities and `data->set.ssh_auth_types`.
5. For SFTP, `SSH_AUTH_DONE` continues into `SSH_SFTP_INIT` and `SSH_SFTP_REALPATH` to establish the SFTP subsystem and resolve the remote home directory before the DO phase begins.
6. The DO phase starts in `SSH_SCP_TRANS_INIT` for SCP or `SSH_SFTP_QUOTE_INIT` for SFTP. The SFTP path then handles quote commands, metadata lookup, directory creation, listing, download/upload initialization, and filetime/info collection through dedicated states.
7. `*_done()` transitions the state machine into `SSH_SCP_DONE` or `SSH_SFTP_CLOSE`; SFTP may queue postquote work through `nextstate`.
8. Disconnect runs a blocking shutdown path (`SSH_SESSION_DISCONNECT`, `SSH_SFTP_SHUTDOWN`, `SSH_SESSION_FREE`) because the multi API does not model long asynchronous disconnects.

## Dependencies

- Compile-time gated by `USE_LIBSSH` and version-checked against libssh 0.9.0+.
- Uses shared cmcurl internals from `urldata.h`, `cfilters.h`, `connect.h`, `progress.h`, `transfer.h`, `select.h`, `curl_trc.h`, `parsedate.h`, and `vssh/vssh.h`.
- Relies on libssh APIs for session setup, known-host queries, public/private key loading, auth methods, SCP, SFTP, and async polling hints.
- Uses dynamic-buffer and parser helpers such as `curlx_dyn_*` and `curlx/strparse.h`.

## Integration Points

- Registers `Curl_protocol_scp` and `Curl_protocol_sftp`, making this file the active SSH backend when cmcurl is built with libssh instead of libssh2.
- Shares common enums and structs from `vssh/ssh.h`, plus common path/range helpers from `vssh/vssh.c`.
- Stores backend state in connection/easy metadata under `CURL_META_SSH_CONN` and `CURL_META_SSH_EASY`, which lets the rest of libcurl retrieve protocol-private state without altering generic structs.
- Reports progress and diagnostics through `infof()`, `failf()`, `Curl_pgrsTime()`, `Curl_pgrsReset()`, and verbose SSH tracing.
- Cooperates with libcurl's multi interface via `myssh_pollset()` and request I/O flags, so the generic event loop can wait on the correct socket direction.

## Risks

- The file is large and state-heavy. Behavioral correctness depends on keeping `sshstate`, `nextstate`, `waitfor`, and the connection/easy metadata synchronized across many exit paths.
- SCP I/O comments explicitly note that libssh's read/write calls are not truly nonblocking, so some code paths are more optimistic than the surrounding state-machine architecture suggests.
- Host verification has several modes with materially different trust behavior: MD5 pinning, known-host lookup, or callback-driven trust-on-first-use logic. Misconfiguration can weaken SSH identity checks.
- Authentication fallback order is subtle. A backend change in libssh return codes or server auth advertisements could unexpectedly skip or repeat auth methods.
- Cleanup is split across state transitions and metadata destructors. Leaks or double-frees would likely surface when a transfer errors mid-state or when connection reuse interacts with partially initialized state.

## Test and Build Signals

- Build gating is explicit: the file is compiled only under `USE_LIBSSH`, and an `#error` in `ssh.h` rejects libssh versions older than 0.9.0.
- `Curl_ssh_init()`, `Curl_ssh_cleanup()`, and `Curl_ssh_version()` provide backend lifecycle hooks and expose a runtime version string of the form `libssh/<version>`.
- Verbose builds get state-transition traces through `Curl_ssh_set_state()` and `Curl_ssh_statename()`, which is the clearest signal that the nonblocking state machine is progressing correctly.
- Runtime diagnostics such as `Failure establishing ssh session`, `Authentication complete`, `Could not load public key file`, and `Disconnect timed out` are the main operational signals for failures in connect/auth/shutdown paths.
- Protocol registration in `Curl_protocol_scp` and `Curl_protocol_sftp` is the integration signal that this backend fully satisfies cmcurl's protocol-handler contract.
