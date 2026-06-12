# Research: sources/cmake/Source/cmFileLock.cxx

## Purpose
This file implements the platform-independent shell of `cmFileLock`: move semantics, destructor cleanup, top-level lock orchestration, and compile-time dispatch to the Unix or Win32 backend implementation.

## Important APIs/Data Structures
- Move constructor and move assignment transfer the platform handle plus `Filename`.
- `~cmFileLock()` automatically releases a held lock and asserts success in debug builds.
- `Lock` validates inputs, prevents double-locking inside one object, opens the file, and selects timeout or blocking behavior.
- `IsLocked` is a simple filename equality check used by `cmFileLockPool`.
- Platform code is injected by including either `cmFileLockUnix.cxx` or `cmFileLockWin32.cxx`.

## Control Flow
`Lock` starts by rejecting empty filenames and already-active lock objects as internal errors. It then records `Filename`, calls `OpenFile`, and chooses `LockWithoutTimeout` or `LockWithTimeout` depending on whether the caller passed `-1` as an unsigned timeout sentinel. Any failure clears `Filename`, leaving the object reusable. The destructor is the final safety net and assumes release must succeed if a filename is still recorded.

## Dependencies
The common layer depends on `cmFileLockResult` for error reporting, `<cassert>` for destructor assertions, and the platform-specific included implementation files for actual file operations.

## Integration Points
`cmFileLockPool` uses `IsLocked` and move semantics from this file to manage lock lifetimes across function, file, and process scopes. The file also establishes the contract consumed by the two platform backends.

## Risks
The destructor assertion means backend release failures become hard assertions during debug-oriented builds. The use of `static_cast<unsigned long>(-1)` as the infinite-wait sentinel requires callers to honor the same convention. Because the platform implementation is textually included, changes to the backend signatures must stay aligned with this common layer.

## Test/Build Signals
Expected checks include move safety, repeated `Lock` rejection, failure cleanup after `OpenFile` or lock errors, and destructor release behavior. Build behavior is platform-split at preprocess time, so both Unix and Win32 compilation paths matter.
