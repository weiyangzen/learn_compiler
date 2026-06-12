# Research: sources/cmake/Source/cmIncludeGuardCommand.cxx

## Purpose
Implements `include_guard()`, CMake’s equivalent of an include-once mechanism with variable, directory, and global scopes.

## Important APIs/Data Structures
- Internal `IncludeGuardScope` enum: `VARIABLE`, `DIRECTORY`, `GLOBAL`.
- `GetIncludeGuardVariableName` hashes `CMAKE_CURRENT_LIST_FILE` with MD5 to derive a stable hidden key.
- `CheckIncludeGuardIsSet` walks parent directory snapshots looking for a directory-scoped property.

## Control Flow
The command accepts zero or one scope argument, defaulting to variable scope. It computes the per-file guard name from the current listfile path, then checks/set state in one of three places: makefile definitions, directory properties traversed through parent snapshots, or global `cmake` properties. If the guard already exists, it sets `ReturnInvoked` so the rest of the included file is skipped.

## Dependencies
Depends on `cmCryptoHash`, `cmMakefile`, `cmStateSnapshot`, `cmStateDirectory`, `cmValue`, `cmStringAlgorithms`, and `cmake`.

## Integration Points
Works closely with the include stack and return semantics: setting `ReturnInvoked` is the mechanism that aborts the rest of the current include body.

## Risks
Guard identity depends entirely on the current listfile path, so path canonicalization differences would change scope keys. Directory-scope lookup walks parents and can be surprising if a caller expects isolation to the current directory only.

## Test/Build Signals
Useful tests should cover repeated include, nested directory scopes, and global-scope interactions. The implementation is small but stateful across include boundaries.
