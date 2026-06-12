# Research: sources/cmake/Source/cmFileLockResult.h

## Purpose
`cmFileLockResult` defines the compact result object used by the file-locking subsystem to represent success, OS failures, timeout, duplicate-lock attempts, and internal misuse.

## Important APIs/Data Structures
- Static factories provide the only construction path for each semantic outcome.
- `using Error = int` stores the platform error code when relevant.
- `IsOk` and `GetOutputMessage` are the public query surface.
- The private `ErrorType` enum distinguishes `OK`, `SYSTEM`, `TIMEOUT`, `ALREADY_LOCKED`, `INTERNAL`, and `NO_FUNCTION`.

## Control Flow
The declared API pushes callers toward value-style result propagation: create through factories, test with `IsOk`, and stringify only when needed. The type carries enough state to defer message formatting until later.

## Dependencies
The header only depends on `<string>` and does not expose platform headers.

## Integration Points
This result type is shared by `cmFileLock`, `cmFileLockPool`, and the platform lock backends. It is the locking subsystem's stable contract boundary.

## Risks
Because `GetOutputMessage` is the only richer query, callers that need machine-readable classification beyond success must preserve the original object instead of relying on strings. The compact design also assumes the listed error categories are sufficient for all lock callers.

## Test/Build Signals
Tests should verify each factory/result combination and ensure string conversion stays stable enough for user diagnostics. Header build sensitivity is minimal.
