# Research: sources/ccache/src/ccache/util/lockfile.hpp
## Purpose
`LockFile` declares ccache’s higher-level path-based lock protocol. Unlike `FileLock`, it includes stale-lock detection, long-lived keepalive support, and platform-specific lock acquisition strategies.

## Important APIs/Data Structures
Important members are `m_lock_file`, `m_alive_file`, optional `m_lock_manager`, and either `m_acquired` or a Windows handle. Public methods include `acquire`, `try_acquire`, `release`, `make_long_lived`, and `acquired`.

## Control Flow
The public API distinguishes blocking and nonblocking acquisition and supports post-acquisition promotion to long-lived mode. Destruction calls `release()`, and implementation details are split between generic `acquire(bool)` and platform-specific `do_acquire`.

## Dependencies
The header depends on `longlivedlockfilemanager.hpp`, `noncopyable.hpp`, `time.hpp`, and `std::filesystem`. It also exposes platform-dependent state layouts via `_WIN32`.

## Integration Points
This lock is used where ccache needs cross-process coordination on shared paths, not just shared descriptors. The alive-file mechanism links directly to `LongLivedLockFileManager`.

## Risks
The comments make the locking contract explicit: short-lived locks can be treated as stale after roughly two seconds unless promoted. Callers that hold locks too long without keepalive support risk concurrent stale-lock breaking.

## Test/Build Signals
Build coverage must span `_WIN32` and non-Windows layouts. Runtime validation should exercise both blocking and nonblocking acquisition plus long-lived keepalive registration.
