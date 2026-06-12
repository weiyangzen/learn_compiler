# Research: sources/cmake/Utilities/cmcurl/lib/curl_memrchr.c
## Purpose
Provides a local fallback implementation of `memrchr()` for platforms that do not supply it. This supports reverse byte searches in portable parser code.

## Important APIs/Data Structures
The only API is `Curl_memrchr(const void *s, int c, size_t n)`. There are no custom structs; the function returns a pointer to the last matching byte or `NULL`.

## Control Flow
When `HAVE_MEMRCHR` is missing, the function starts at the final byte in the range and walks backward until it either finds the target byte or reaches the beginning. If the platform already has `memrchr()`, the implementation compiles to nothing.

## Dependencies
It depends only on `curl_memrchr.h` and `curl_setup.h`. The implementation uses `CURL_UNCONST` when returning a non-const pointer into a const buffer.

## Integration Points
Reverse-search users such as the cookie-domain hashing helper can rely on this function through the header macro alias. That keeps call sites portable without adding local platform branches.

## Risks
The backward loop depends on pointer arithmetic being done carefully around empty ranges; the implementation guards that with `if(n > 0)`. Because this is a fallback, behavior drift from libc `memrchr()` would affect only some platforms.

## Test/Build Signals
`HAVE_MEMRCHR` is the decisive build gate. Tests should cover empty input, not-found cases, and matches at both ends of the buffer.
