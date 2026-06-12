# Research: sources/ccache/src/ccache/storage/remote/helper.cpp

## Purpose
Implements the remote-storage adapter that talks to an external helper process over a Unix socket or Windows named pipe, including helper discovery, spawning, connection, and operation forwarding.

## Important APIs/data structures
Major pieces are `generate_endpoint_name`, `get_helper_ipc_dir`, `build_helper_env`, `spawn_helper`, the internal `HelperBackend : RemoteStorage::Backend`, and the public `Helper` factory. `HelperBackend` owns endpoint paths, helper attributes, timeout settings, and a `Client` instance.

## Control flow
The file first derives a stable endpoint name from user identity, URL, and attributes. If a helper executable is configured, `spawn_helper()` launches it in a detached process with `CRSH_*` environment variables describing the endpoint and backend config. `HelperBackend::ensure_connected()` tries an existing helper first, then uses a lock file to avoid duplicate spawns, then polls until the new helper is reachable or a spawn timeout expires. Once connected, `finalize_connection()` optionally queries helper info, logs capabilities/diagnostics, and requires `get_put_remove` support. `get`, `put`, and `remove` simply translate `Client` errors into backend failures, with `put` preferring `exists` when overwrite is disabled.

## Dependencies
Depends on `Client`, process-management utilities, environment helpers, lock files, timers, and platform-specific spawn/socket behavior. On POSIX it also depends on FD enumeration and `posix_spawn` file-action management to avoid leaking inherited descriptors.

## Integration points
`storage.cpp` chooses this path for `crsh:` URLs or when a scheme-specific helper executable exists. The helper environment variables and protocol must match the server-side helper implementation and its documented spec. `stop_remote_storage_helpers()` eventually exercises the `stop()` path implemented here.

## Risks
This path combines process management, IPC, and configuration propagation, so failures can come from permissions, stale sockets, timeout tuning, or endpoint collisions. The code intentionally suppresses inherited descriptors to avoid interfering with external build systems, which is correct but platform-sensitive. Helper capability mismatches or slow startup turn into runtime backend failures.

## Test/build signals
The code contains detailed logging and explicit timeout/failure categories, indicating real-world operational debugging is expected. Successful integration requires both client protocol tests and end-to-end helper spawn/connect tests on each platform family.
