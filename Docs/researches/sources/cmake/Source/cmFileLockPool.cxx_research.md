# Research: sources/cmake/Source/cmFileLockPool.cxx

## Purpose
This file implements the scope-aware lock manager that CMake uses to prevent duplicate file locks across function, file, and process lifetimes. It layers scope stacks and duplicate detection over the single-lock primitive in `cmFileLock`.

## Important APIs/Data Structures
- Top-level methods `PushFunctionScope`, `PopFunctionScope`, `PushFileScope`, and `PopFileScope` manage nested scope stacks.
- `LockFunctionScope`, `LockFileScope`, and `LockProcessScope` choose the correct `ScopePool`.
- `Release` searches all active scopes for an explicit unlock target.
- `ScopePool` owns `std::vector<cmFileLock> Locks` and provides `Lock`, `Release`, and `IsAlreadyLocked`.

## Control Flow
Every lock path first asks `IsAlreadyLocked`; duplicate requests return `MakeAlreadyLocked` before hitting the OS. Function-scope locks additionally require a non-empty function stack or return `MakeNoFunction`. Successful locks create a temporary `cmFileLock`, acquire the OS lock, and move it into the owning scope vector. Release walks each scope in order and calls `cmFileLock::Release` on the matching entry if found.

## Dependencies
This implementation depends on `cmFileLock` for the actual lock lifecycle, `cmFileLockResult` for result propagation, `<algorithm>` for duplicate scans, and `<cassert>` for stack underflow checks.

## Integration Points
The class is the main user of `cmFileLock` within the listed subset. It is designed to be owned by a higher-level interpreter layer that pushes and pops scopes as CMake enters and leaves files or functions.

## Risks
Released locks are not erased from `ScopePool::Locks`; instead, the embedded `cmFileLock` clears its filename. That keeps semantics correct for `IsAlreadyLocked`, but vectors can retain inert objects over long runs. Scope-pop methods rely on assertions rather than recoverable errors, so misuse is a programmer bug rather than a script-level failure.

## Test/Build Signals
Important checks include nested scope push/pop discipline, duplicate lock rejection across different scope types, `MakeNoFunction` behavior, explicit release, and reuse after release. There are no direct platform branches here, but effective coverage depends on backend lock implementations succeeding underneath.
