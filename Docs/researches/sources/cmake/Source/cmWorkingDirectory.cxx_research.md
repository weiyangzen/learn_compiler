# Research: sources/cmake/Source/cmWorkingDirectory.cxx

## Purpose
Implements an RAII helper that temporarily changes the logical working directory and restores the original directory on destruction.

## Important APIs/Data Structures
- Constructor captures `OldDir` from `cmSystemTools::GetLogicalWorkingDirectory()` and immediately calls `SetDirectory`.
- `SetDirectory` uses `cmSystemTools::SetLogicalWorkingDirectory` and stores a human-readable error string on failure.
- `Pop` restores the original directory once and clears `OldDir` to make the operation idempotent.

## Control Flow
Construction snapshots the current directory and attempts the first transition. Destruction always calls `Pop`, so restoration happens even when later code exits early. `Pop` guards against multiple restores by clearing `OldDir` after a successful or attempted reset.

## Dependencies
- `cmSystemTools` for logical working-directory operations.
- `cmStringAlgorithms` for `cmStrCat`.

## Integration Points
This helper is suitable anywhere CMake code needs scoped directory switching without manually balancing success and cleanup paths.

## Risks
If restoring `OldDir` fails during destruction, the only observable signal is the stored error string, which callers may never inspect. The class manipulates process-global working-directory state, so it is not safe for concurrent use across threads.

## Test/Build Signals
Tests should cover successful switching, constructor failure, repeated `Pop()` calls, and destructor-based restoration. Build risk is low because the implementation is small and relies on stable `cmSystemTools` primitives.
