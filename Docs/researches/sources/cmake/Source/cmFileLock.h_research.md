# Research: sources/cmake/Source/cmFileLock.h

## Purpose
`cmFileLock` declares CMake's cross-platform advisory exclusive file-lock abstraction. It hides the OS-specific lock handle and exposes a minimal API for acquire, release, and lock ownership checks.

## Important APIs/Data Structures
- Public API: `Lock`, `Release`, and `IsLocked`.
- The type is movable but not copyable, which matches unique ownership of OS lock handles.
- Private helpers split the workflow into `OpenFile`, `LockWithoutTimeout`, and `LockWithTimeout`.
- Storage differs by platform: Unix uses an `int` file descriptor, while Win32 uses a `HANDLE` plus `OVERLAPPED`.

## Control Flow
The declared interface suggests a strict lifecycle: open the target file, acquire an exclusive advisory lock, optionally wait with timeout, then explicitly or implicitly release it. `IsLocked` is intentionally lightweight so higher-level code can detect duplicate lock attempts before calling into the OS.

## Dependencies
The header depends on `_WIN32` compile-time branching, forward-declares `cmFileLockResult`, and uses `<memory>` only for the Win32 `OVERLAPPED` holder.

## Integration Points
This class is consumed by `cmFileLockPool` for scope-based lock management and by `cmFileLockResult` for lock outcome reporting. The actual backend logic lives in the platform-specific implementation files included by `cmFileLock.cxx`.

## Risks
The API assumes the target file already exists and is lockable in a backend-specific way. Because the class is advisory-only, correctness depends on all cooperating actors using the same lock discipline. The filename-based `IsLocked` check is also a logical identity check, not a canonicalized path comparison.

## Test/Build Signals
Coverage should include lock acquisition/release, timeout behavior, move-only ownership, and duplicate-lock prevention at the pool layer. Build sensitivity is explicit because the class layout changes under `_WIN32`.
