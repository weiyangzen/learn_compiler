# Research: sources/ccache/src/ccache/util/lockfile.cpp
## Purpose
`lockfile.cpp` implements ccache’s path-based interprocess locking protocol, including stale-lock detection on non-Windows systems, jittered retry loops, and Windows handle-based mutual exclusion.

## Important APIs/Data Structures
Important pieces are `LockFile::acquire`, `try_acquire`, `release`, private `acquire(bool)`, platform-specific `do_acquire`, `get_last_lock_update`, and the local `RandomNumberGenerator`. Non-Windows state revolves around a `.lock` path and matching `.alive` file; Windows uses a handle opened with exclusive sharing.

## Control Flow
Acquisition logs intent, delegates to `do_acquire`, then on success creates the `.alive` marker and optionally registers it with `LongLivedLockFileManager`. The non-Windows `do_acquire` loop tries to create a symlink or exclusive file, inspects existing lock content, checks `.alive` mtime for activity, and after a 2-second inactivity threshold may break stale locks by deleting both alive and lock files before retrying with randomized sleep. The Windows branch repeatedly calls `CreateFile` with exclusive sharing and `FILE_FLAG_DELETE_ON_CLOSE`, sleeping and retrying on sharing violations until success or timeout of the blocking policy.

## Dependencies
It depends on assertions, direntry/file/filesystem helpers, logging, path/process helpers, `wincompat.hpp`, randomness, threads, and platform file APIs.

## Integration Points
This is the main high-level synchronization primitive for cache paths and any persistent cross-process coordination in ccache. Its long-lived mode integrates directly with `LongLivedLockFileManager`.

## Risks
The source documents an inherent race when breaking stale locks, even with randomized delay to reduce risk. The non-Windows protocol assumes symlink support or falls back to weaker behavior; on `EPERM` it grants the lock anyway because some filesystems cannot create symlinks.

## Test/Build Signals
Critical signals include stale-lock breaking, alive-file refresh interaction, Cygwin/MSYS2 fallback behavior, and Windows exclusive open retry behavior. This file is one of the most platform- and timing-sensitive modules in the subset.
