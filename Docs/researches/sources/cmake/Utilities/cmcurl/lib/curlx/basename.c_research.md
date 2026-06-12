# Research: sources/cmake/Utilities/cmcurl/lib/curlx/basename.c

## Purpose
- Supplies a minimal fallback `basename` implementation when the platform does not provide one.

## Important APIs/Data Structures
- Implements `curlx_basename(char *path)`.
- No custom structs or globals are used.

## Control Flow
- Compiled only when `HAVE_BASENAME` is not defined.
- Runtime logic scans the input for the last `/` and `\\`, then returns a pointer just after the later separator; if neither is found, it returns the original pointer.

## Dependencies
- Depends on `curl_setup.h` and `curlx/basename.h`.
- Uses `strrchr` from the C library.

## Integration Points
- Gives path-parsing callers a portable name-extraction helper without forcing every platform to supply `basename()`.
- The implementation handles both POSIX and Windows-style separators.

## Risks
- The local fallback deliberately ignores many edge cases documented by POSIX, including `NULL`, empty strings, all-slash inputs, and potential in-place mutation semantics.
- It returns a pointer into the original string rather than copying.

## Test/Build Signals
- Build signal is the `HAVE_BASENAME` feature toggle.
- No explicit unit-test marker is present; edge-case behavior would need dedicated tests if callers depend on strict POSIX semantics.

