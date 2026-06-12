# Research: sources/distcc/src/lock.c

## Purpose
- Manages per-host lock files so distcc can enforce slot usage and avoid oversubscribing unavailable hosts.

## Important APIs/Data Structures
- Exports `dcc_make_lock_filename`, `dcc_unlock`, `dcc_open_lockfile`, and `dcc_lock_host`.
- Defines static localhost `struct dcc_hostdef` instances `dcc_hostdef_local` and `dcc_hostdef_local_cpp`.
- Uses OS-specific locking primitives through `fcntl`, `flock`, or `lockf`.

## Control Flow
- `dcc_make_lock_filename` derives a lockfile path from the host definition and lock directory.
- `dcc_open_lockfile` opens or creates the file with permissive sharing semantics.
- `dcc_lock_host` short-circuits down hosts, builds the filename, opens it, and attempts a nonblocking advisory lock.
- `dcc_unlock` releases the platform-specific lock and closes the descriptor.

## Dependencies
- Depends on `hosts.h`, `lock.h`, `exitcode.h`, and unlisted lock-directory/path helpers.
- Uses filesystem and locking syscalls with conditional compilation per platform.

## Integration Points
- Remote and local compile scheduling use these locks to model slot occupancy.
- The exported localhost hostdefs let other modules represent local execution using the same scheduling structures.

## Risks
- Advisory file locking semantics vary by platform and filesystem.
- Lockfile naming must stay collision-free across users/hosts while remaining shareable.
- Failures can look like “busy” even when the underlying problem is permissions or stale lock state.

## Test/Build Signals
- Portability-sensitive module that benefits from platform-specific integration tests.
- The presence of multiple lock backends is a strong build signal that this code has historically needed compatibility maintenance.
