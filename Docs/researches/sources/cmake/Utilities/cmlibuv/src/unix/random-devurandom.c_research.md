# Research: sources/cmake/Utilities/cmlibuv/src/unix/random-devurandom.c

## Purpose
Implements libuv random-byte acquisition through `/dev/random` seeding and `/dev/urandom` reads for platforms that lack or do not use syscall-based entropy sources.

## Important APIs/Data Structures
- `uv__random_readpath()` is the core helper: open path, verify it is a character device, then read exactly `buflen` bytes.
- `uv__random_devurandom_init()` performs a one-byte `/dev/random` read once per process.
- `uv__random_devurandom()` is the exported fallback that gates `/dev/urandom` reads on successful one-time initialization.

## Control Flow
- The helper retries interrupted reads, rejects EOF and non-character devices, and closes the fd on all paths.
- Initialization runs under `uv_once`; its result is cached in static `status`.
- Subsequent calls either return the cached init error or pull bytes from `/dev/urandom`.

## Dependencies
- libuv helpers: `uv_once`, `uv__open_cloexec`, `uv__fstat`, `uv__close`.
- Unix file/device APIs: `read`, `stat`, `S_ISCHR`.

## Integration Points
- Serves as one entropy backend among several (`getentropy`, `getrandom`, sysctl-based fallbacks).
- Likely selected by higher-level libuv random dispatch code when stronger direct kernel APIs are unavailable.

## Risks
- The one-byte `/dev/random` seed step can block indefinitely on low-entropy systems by design.
- Rejecting non-character devices is protective but means container or emulation environments with unusual device nodes may fail.
- The backend is synchronous and fully blocking; large reads happen in-process.

## Test/Build Signals
- `uv_once` and explicit device-type checking are strong signals this backend is meant as a cautious fallback, not the preferred fast path.
- Validation should cover short reads, EINTR handling, missing device nodes, and repeated calls reusing cached init status.
- No self-tests exist in the file; correctness depends on integration tests around public random APIs.
