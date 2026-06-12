# Research: sources/distcc/src/lock.h

## Purpose
- Declares the host-locking API used to coordinate slot usage across distcc processes.

## Important APIs/Data Structures
- Exports `dcc_lock_host`, `dcc_unlock`, `dcc_make_lock_filename`, and `dcc_open_lockfile`.
- No structs are defined here; the API relies on `struct dcc_hostdef` from `hosts.h`.

## Control Flow
- Header only. The implied sequence is derive/open a lockfile, lock the host, and later unlock via the returned descriptor.

## Dependencies
- Assumes `struct dcc_hostdef` is already declared by the including translation unit.
- Implemented in `lock.c`.

## Integration Points
- Used by scheduler-facing code such as remote compilation and execution management.

## Risks
- Raw descriptor-based API requires disciplined cleanup on all error paths.
- Include ordering and type visibility are left to callers.

## Test/Build Signals
- Small contract with a platform-sensitive implementation behind it.
- Build failures would typically surface as missing host-type declarations or signature mismatches.
