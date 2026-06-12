# Research: sources/cmake/Utilities/cmcurl/lib/vssh/ssh.h

## Purpose

This header defines the shared SSH protocol contract used by cmcurl's SCP/SFTP backends. It centralizes protocol declarations, the SSH state-machine enum, backend-neutral per-request and per-connection data structures, metadata keys, compile-time version gating, and the small set of backend lifecycle hooks exposed to the rest of libcurl.

## Important APIs and Data Structures

- `extern const struct Curl_protocol Curl_protocol_sftp` and `Curl_protocol_scp` declare the protocol handlers that backend implementations register.
- `sshstate` is the master enum for all SSH connection and transfer phases, from `SSH_INIT` through authentication, SFTP quote/listing/upload/download states, SCP completion states, session teardown, and `SSH_STOP`.
- `struct SSHPROTO` stores per-easy-handle request state. Its common member is the decoded remote `path`; the libssh2 variant adds readdir buffers and attribute scratch space.
- `struct ssh_conn` is the per-connection backend state object. Common members track auth materials, current/next state, quote command pointers, home directory, create-dirs progress, poll-direction flags, and accept-failure policy. The `USE_LIBSSH` and `USE_LIBSSH2` branches then add backend-specific session, file, and auth-agent fields.
- Metadata keys `CURL_META_SSH_EASY` and `CURL_META_SSH_CONN` define how backends attach these structures to libcurl easy/connection objects.
- Backend entry points are declared as `Curl_ssh_init()`, `Curl_ssh_cleanup()`, `Curl_ssh_version()`, and `Curl_ssh_attach()`, with no-op macros when `USE_SSH` is disabled.

## Control Flow

1. The header first exposes protocol handlers and then conditionally includes either libssh2 or libssh public headers, depending on the active SSH backend.
2. It defines the full `sshstate` graph used by both backend implementations, allowing shared logging and common control logic to refer to the same state IDs.
3. It declares `Curl_ssh_set_state()` and the `myssh_to()` macro wrapper, establishing a single state-transition API that backends are expected to use.
4. It defines `SSHPROTO` and `ssh_conn` so backend `.c` files can allocate/request protocol-private state and store it in metadata.
5. At the end, it declares backend lifecycle functions when `USE_SSH` is enabled and substitutes stub macros when SSH support is not built.

## Dependencies

- Depends on `curl_setup.h` and `urldata.h` for base types, `CURLcode`, protocol flags, and libcurl internal structs.
- Includes libssh2 headers under `USE_LIBSSH2` or libssh headers under `USE_LIBSSH`, making the structure layout backend-dependent at compile time.
- References dynamic-buffer types and libcurl connection/easy types indirectly through included internal headers.

## Integration Points

- This is the shared header consumed by both `libssh.c` and `libssh2.c`; keeping the enum and struct layouts consistent here is what allows the rest of cmcurl to treat either backend through the same higher-level protocol contract.
- The metadata-key constants are the integration seam with libcurl's generic metadata store.
- `Curl_ssh_set_state()` and `Curl_ssh_statename()` integrate with verbose tracing in `vssh.c` and the backend implementations.
- The no-op macros in the `!USE_SSH` branch let non-SSH builds compile callers without scattering `#ifdef` checks throughout the codebase.

## Risks

- `sshstate` is a cross-file contract. Adding, removing, or reordering states requires synchronized changes in verbose state-name tables and backend dispatch switches.
- `struct ssh_conn` mixes common and backend-specific fields behind preprocessor branches. Code that assumes the wrong branch or touches fields outside its backend will fail at compile time or, worse, during maintenance refactors.
- The header contains build-time version enforcement for both libssh and libssh2. Upgrading supported backend versions may require structural changes here before implementation files can use new APIs safely.
- Metadata keys are string constants; accidental reuse elsewhere in the codebase would collide with SSH state storage.

## Test and Build Signals

- Build signals are strong and explicit: unsupported libssh or libssh2 versions trigger `#error`, and `USE_SSH` controls whether the real API or stub macros are visible.
- `CURLVERBOSE` toggles the declaration of `Curl_ssh_statename()`, signaling that state-name tracing is an intended debugging surface.
- The presence of protocol handler declarations and lifecycle hooks is the compile-time signal that a backend must provide the full SCP/SFTP integration surface.
- `CURL_PATH_MAX` and the state enum breadth indicate that directory listing, quoting, SCP, and SFTP operations are all expected parts of the backend contract, which is useful when validating whether a backend implementation is complete.
