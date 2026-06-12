# Research: sources/cmake/Utilities/cmlibuv/src/strscpy.h

## Purpose
This header declares `uv__strscpy()` and documents its safe-copy semantics for libuv internals. It exists so internal code can use a single bounded-copy helper without re-encoding platform-specific `ssize_t` handling.

## Important APIs/Data Structures
- `ssize_t uv__strscpy(char* d, const char* s, size_t n);`
- The comment explicitly states that the function copies at most `n - 1` bytes, NUL-terminates unless `n == 0`, and returns `UV_E2BIG` on truncation.
- No structs are defined here.

## Control Flow
- No executable flow exists in the header. The important behavior is the API contract documented in comments and implemented in `strscpy.c`.

## Dependencies
- Includes `uv.h` instead of `<stddef.h>` / custom `ssize_t` glue so Windows builds inherit libuv’s portable type definitions.

## Integration Points
- Internal files include this header whenever they need a bounded string copy with libuv error semantics.
- It is referenced indirectly by networking, platform, and path-handling code.

## Risks
- Because it is internal-only, misuse usually appears as local truncation bugs rather than API misuse visible to application code.
- Divergence between the comment and the implementation would be costly because many callers trust the helper’s exact contract.

## Test/Build Signals
- Build sensitivity is low, but the include choice (`uv.h`) shows it is meant to be portable across Unix and Windows without duplicated typedef logic.
