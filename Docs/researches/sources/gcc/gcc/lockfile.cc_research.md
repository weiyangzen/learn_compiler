# Research: sources/gcc/gcc/lockfile.cc

## Purpose
`lockfile.cc` implements a small process-synchronization wrapper around file locks. It is intended to provide blocking write locks, nonblocking write locks, blocking read locks, unlock, and a feature probe for whether the platform supports the expected `fcntl` interface.

## Important APIs/data structures
- `lockfile::lock_write()` opens the file and acquires an exclusive lock, blocking with `F_SETLKW` when supported.
- `lockfile::try_lock_write()` performs the nonblocking exclusive variant using `F_SETLK`.
- `lockfile::lock_read()` acquires a shared/read lock.
- `lockfile::unlock()` should release the lock and close the descriptor.
- `lockfile::lockfile_supported()` returns whether the build detected usable `fcntl` locking support.
- `LOCKFILE_USE_FCNTL` is defined only when both `HAVE_FCNTL_H` and `HOST_HAS_F_SETLKW` are available.

## Control flow
Each lock-acquisition method opens `filename` with `O_RDWR | O_CREAT`, initializes a `struct flock`, and then issues the appropriate `fcntl` call when locking support is compiled in. `try_lock_write()` distinguishes “could not lock” from other states by returning `1` after closing the descriptor. `unlock()` is meant to release the lock and close the open descriptor. `lockfile_supported()` is a compile-time capability branch.

## Dependencies
- GCC portability headers: `config.h`, `system.h`.
- Public class declaration: `lockfile.h`.
- Host OS file APIs: `open`, `close`, `fcntl`, `errno`, `EINTR`, `SEEK_SET`, and `getpid`.

## Integration points
- Meant to back higher-level GCC code that needs cross-process coordination while staying inside C++ rather than shell scripts.
- Uses GCC portability macros to avoid assuming `fcntl` locking exists everywhere.

## Risks
- The implementation appears inconsistent around lock state: `unlock()` only runs when `fd < 0`, which is the opposite of the expected “descriptor is open” condition.
- `lockfile::locked()` in the header also appears inverted relative to the comment, suggesting state-handling bugs across the class.
- On platforms without `LOCKFILE_USE_FCNTL`, methods still open/create the file but provide no actual inter-process exclusion.
- There is no destructor, so callers must remember to `unlock()` explicitly.

## Test/build signals
- Return codes distinguish open failure (`-1`), lock contention in `try_lock_write()` (`1`), and success (`0`).
- The compile-time feature probe is the main portability signal.
- Any real validation should include concurrency tests, because build-only checks will not catch the apparent state-logic bugs.
