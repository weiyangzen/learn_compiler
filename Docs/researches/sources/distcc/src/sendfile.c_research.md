# Research: sources/distcc/src/sendfile.c

## Purpose
Wraps platform-specific `sendfile()` variants behind a distcc helper that streams file contents to sockets efficiently, with a fallback to ordinary read/write copying.

## Important APIs/data structures
- `sys_sendfile()` is compiled differently for FreeBSD, Linux/GNU, HP-UX, macOS, or unsupported systems.
- `dcc_pump_sendfile()` is the exported high-level transfer loop.
- The code relies on file offsets and socket blocking semantics rather than custom buffers.

## Control flow
`dcc_pump_sendfile()` loops until all bytes are sent. On `EAGAIN` it waits for socket writability with `dcc_select_for_write()`. On `EINTR` it retries. If the first `sendfile()` attempt fails for a nonrecoverable reason, it falls back to `dcc_pump_readwrite()`. Mid-stream failures after partial transfer are treated as hard I/O errors because the code does not reposition the input fd for a safe fallback path.

## Dependencies
Depends on platform `sendfile` headers and distcc network I/O helpers from `util.h`/related modules, especially timeout selection and the read/write fallback implementation.

## Integration points
Used by file transfer paths when distcc sends object files or other file payloads across the network. It is an optimization layer, not a protocol layer.

## Risks
Semantics vary by platform, so portability branches are easy to regress. The fallback-to-read/write path only exists when `offset == 0`; later failures become fatal. Unsupported platforms log a warning and return `ENOSYS`, which requires callers to have another copy path available.

## Test/build signals
Build signals come from the right `HAVE_SENDFILE` and OS macros. Runtime confidence comes from successful large file transfers, correct retry behavior under `EINTR`/`EAGAIN`, and sensible fallback on filesystems that do not support `sendfile()`.
