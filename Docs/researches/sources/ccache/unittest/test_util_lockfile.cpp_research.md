# Research: sources/ccache/unittest/test_util_lockfile.cpp

## Purpose
This file validates file-based locking behavior, including short-lived and long-lived lock modes, directory creation, and stale-lock recovery.

## Important APIs/data structures
- `util::LockFile` with `acquire`, `try_acquire`, `release`, `acquired`, and `make_long_lived`.
- `util::LongLivedLockFileManager`.
- Sentinel files `*.lock` and `*.alive` represented through `DirEntry`.
- Timestamp manipulation via `util::set_timestamps`.

## Control flow
The suite checks lock lifecycle for standard and long-lived locks, confirms that nested directories are created automatically, and on non-Windows platforms simulates stale locks by aging the `.alive` file and verifying both blocking and non-blocking acquisition paths can break the stale lock.

## Dependencies
The file depends on `ccache/util/lockfile.hpp`, `direntry.hpp`, `file.hpp`, `time.hpp`, `wincompat.hpp`, doctest, optional `unistd.h`, and `testutil.hpp`.

## Integration points
Lock files protect shared cache metadata and storage operations. The distinction between short-lived and long-lived modes reflects real ccache coordination patterns across concurrent processes.

## Risks
The suite is platform-conditional and relies on filesystem timestamp behavior and symlink support on POSIX. It does not cover cross-process races beyond the stale-lock simulation.

## Test/build signals
The `LockFile` suite is a useful signal that basic cache coordination primitives still create, maintain, and recover locks correctly.
