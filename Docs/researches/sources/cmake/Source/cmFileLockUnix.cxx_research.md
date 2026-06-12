# Research: sources/cmake/Source/cmFileLockUnix.cxx

## Purpose
This file provides the POSIX backend for `cmFileLock`, implementing file opening, advisory locking with `fcntl`, timeout polling, and release behavior.

## Important APIs/Data Structures
- `OpenFile` opens the target in `O_RDWR` mode.
- `LockWithoutTimeout` uses `F_SETLKW` for blocking exclusive acquisition.
- `LockWithTimeout` uses non-blocking `F_SETLK` plus retry/delay logic.
- `Release` unlocks with `F_UNLCK`, closes the descriptor, and clears object state.
- `LockFile` wraps the `fcntl` call with a `struct flock` spanning the whole file.

## Control Flow
The backend opens an existing file descriptor, then either blocks until `fcntl` succeeds or polls once per second while the error is `EACCES` or `EAGAIN`. Reaching zero remaining seconds returns `MakeTimeout`. Release always clears `Filename`, closes the descriptor, and returns success only if the unlock call itself succeeded.

## Dependencies
The implementation depends on `<fcntl.h>`, `<unistd.h>`, `<cstdio>` for `SEEK_SET`, `errno`, and `cmSystemTools::Delay`.

## Integration Points
This code is textually included by `cmFileLock.cxx` on non-Windows platforms and must therefore satisfy the private backend method declarations in `cmFileLock.h`.

## Risks
The backend assumes the file already exists and is writable enough for `O_RDWR`. Timeout polling is coarse-grained at one second and only treats `EACCES`/`EAGAIN` as retryable. Because locking is advisory, external writers that ignore `fcntl` can still violate intended coordination.

## Test/Build Signals
Coverage should include open failure, blocking lock success, timeout behavior under contention, release after success, and error propagation from `fcntl`. Build sensitivity is strong on POSIX feature availability and statically selected lock constants.
