# Research: sources/cmake/Utilities/cmcurl/lib/curlx/strcopy.c

## Purpose
- Implements a small bounded string-copy helper used to avoid unsafe `strcpy`-style behavior.

## Important APIs/Data Structures
- Exposes `curlx_strcopy(char *dest, size_t dsize, const char *src, size_t slen)`.

## Control Flow
- If `slen < dsize`, copies exactly `slen` bytes and appends a NUL terminator.
- Otherwise, if the destination size is non-zero, writes an empty string by setting `dest[0] = 0`.

## Dependencies
- Depends on `curl_setup.h` and `curlx/strcopy.h`.

## Integration Points
- Used by formatting/error helpers that already know the source length and want a predictable “copy-or-empty” contract.

## Risks
- It does not perform truncation; oversize input becomes an empty destination, which callers must understand.
- The `DEBUGASSERT(slen < dsize)` means misuse is loud in debug builds but only falls back to emptying the destination in release builds.

## Test/Build Signals
- Debug builds exercise the assertion path.
- Useful regression cases are exact-fit minus one, oversize input, and zero-sized destination handling.

