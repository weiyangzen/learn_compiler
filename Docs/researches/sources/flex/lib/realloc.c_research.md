# Research: sources/flex/lib/realloc.c

## Purpose
This file provides an Autoconf-style replacement for `realloc` that normalizes zero-size requests and ensures `errno` is set on allocation failure.

## Important APIs/data structures
- Exported function `rpl_realloc(void *p, size_t n)`.
- Uses `#undef realloc` and `#undef malloc` to avoid wrapper recursion.

## Control flow
- Converts `n == 0` into a one-byte allocation request.
- If `p == NULL`, falls back to `malloc(n)`; otherwise calls system `realloc`.
- On failure, sets `errno = ENOMEM` before returning `NULL`.

## Dependencies
- Depends on `config.h`, stdlib, and errno.

## Integration points
- Used when configure selects replacement allocation semantics, including some bootstrap/cross-build paths.

## Risks
- Callers relying on platform-specific `realloc(ptr, 0)` semantics will instead get flex’s normalized behavior.

## Test/build signals
- Alongside `malloc.c`, this signals deliberate portability hardening around C library corner cases.
