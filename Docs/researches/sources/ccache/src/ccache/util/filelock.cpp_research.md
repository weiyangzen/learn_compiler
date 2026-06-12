# Research: sources/ccache/src/ccache/util/filelock.cpp
## Purpose
`filelock.cpp` implements blocking exclusive file-descriptor locking for both POSIX and Windows. It gives ccache a small, reusable interprocess lock primitive decoupled from path-based stale-lock handling.

## Important APIs/Data Structures
The implementation centers on `FileLock::acquire()` and `FileLock::release()`. POSIX uses `struct flock` with `fcntl`, while Windows maps the fd to a `HANDLE` and uses `LockFileEx` and `UnlockFileEx`.

## Control Flow
`acquire()` rejects invalid descriptors, then performs a blocking OS lock call. The POSIX path retries `fcntl(..., F_SETLKW, ...)` on `EINTR`; the Windows path builds a zeroed `OVERLAPPED` and requests an exclusive range lock. `release()` is a no-op when not acquired, otherwise it performs the complementary unlock and clears `m_acquired`.

## Dependencies
The file uses `<fcntl.h>`, `<sys/file.h>`, `<unistd.h>`, or Win32 I/O headers depending on platform, plus standard error headers for retry/error handling.

## Integration Points
Its main in-scope consumer is `logging.cpp`, where a `FileLock` guards append writes. The class is also suitable for any descriptor-backed mutual exclusion inside the util layer.

## Risks
This is advisory locking, so it only works when all participants cooperate. The Windows and POSIX semantics are not identical, and lock state is stored in the wrapper, so external descriptor manipulation can invalidate assumptions.

## Test/Build Signals
Build coverage must exercise both `_WIN32` and non-Windows branches. The POSIX path’s `EINTR` retry loop and the Windows `_get_osfhandle` translation are the main platform-sensitive behaviors.
