# Research: sources/cmake/Source/cmFileLockPool.h

## Purpose
`cmFileLockPool` declares the higher-level policy object that manages file locks by scope instead of leaving callers to track raw `cmFileLock` instances themselves.

## Important APIs/Data Structures
- Public scope management API: `PushFunctionScope`, `PopFunctionScope`, `PushFileScope`, `PopFileScope`.
- Public lock API: `LockFunctionScope`, `LockFileScope`, `LockProcessScope`, and `Release`.
- The nested `ScopePool` class wraps a `std::vector<cmFileLock>` and provides per-scope lock bookkeeping.
- Internal storage separates `FunctionScopes`, `FileScopes`, and a single `ProcessScope`.

## Control Flow
The interface makes scope choice explicit at call sites. Function and file scopes are stack-based, while process scope is always available. Internal duplicate detection is exposed through the private `IsAlreadyLocked` helper and the nested `ScopePool::IsAlreadyLocked`.

## Dependencies
The header depends directly on `cmFileLock` and forward-declares `cmFileLockResult`.

## Integration Points
The pool is the natural coordination point for any command that wants CMake-level scoped locks instead of ad hoc OS-handle management. It sits between script-level scope tracking and the lower-level `cmFileLock` abstraction.

## Risks
This API assumes callers correctly mirror push/pop events with the actual interpreter scope nesting. Because duplicate detection is keyed by filename strings, inconsistent path normalization at the caller layer could bypass intended protection.

## Test/Build Signals
Tests should focus on scope semantics rather than OS locking details: duplicate detection across scopes, empty function scope handling, and correct cleanup when scopes are popped. Header build sensitivity is low.
