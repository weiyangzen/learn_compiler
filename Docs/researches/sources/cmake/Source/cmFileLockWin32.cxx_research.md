# Research: sources/cmake/Source/cmFileLockWin32.cxx

## Purpose
This file provides the Win32 backend for `cmFileLock`, using `CreateFileW`, `LockFileEx`, `UnlockFileEx`, and `OVERLAPPED` events to implement exclusive advisory locking with optional timeout.

## Important APIs/Data Structures
- `LOCK_LEN` is set to `-1` cast to `unsigned long`, effectively covering the whole file range.
- The constructor allocates and zero-initializes an `OVERLAPPED` structure.
- `OpenFile` opens an existing file with read/write access and shared read/write semantics.
- `LockWithTimeout` handles `ERROR_LOCK_VIOLATION`, `ERROR_IO_PENDING`, and other failures differently.
- `LockFile` creates an event for the `OVERLAPPED` structure and calls `LockFileEx`.

## Control Flow
The backend opens the file through the Windows extended-path helper, then attempts either blocking or fail-immediately exclusive locking. The timed path loops on `ERROR_LOCK_VIOLATION`, waits on the async event for `ERROR_IO_PENDING`, and converts elapsed time or unexpected wait results into `TIMEOUT` or `SYSTEM` outcomes. `Release` zeros the `OVERLAPPED`, unlocks, closes the file handle, resets state, and reports the OS result.

## Dependencies
It depends on Win32 headers and APIs, `cmSystemTools::ConvertToWindowsExtendedPath`, `cmSystemTools::Delay`, and `cm::make_unique`.

## Integration Points
Like the Unix backend, this file is included directly from `cmFileLock.cxx` and therefore implements the private backend half of the `cmFileLock` class.

## Risks
Handle and event lifecycle are delicate here. Each lock attempt creates an event and later closes it, so reuse assumptions must remain aligned with the current code path. Timeout behavior combines active retry and event waiting, which is more complex than the POSIX implementation. Path handling also depends on the correctness of the extended-path conversion.

## Test/Build Signals
Important checks include lock contention timeout, async `ERROR_IO_PENDING` handling, release after success, and failure propagation when `CreateFileW` or `CreateEvent` fails. Build sensitivity is entirely Win32-specific.
