# Research: sources/cmake/Utilities/cmcurl/lib/curlx/strdup.c

## Purpose
- Implements internal duplication helpers for raw memory, NUL-terminated byte strings of known length, and wide strings on Windows.

## Important APIs/Data Structures
- Public helpers are `curlx_wcsdup` (Windows), `curlx_memdup`, and `curlx_memdup0`.
- No custom structs or globals are used.

## Control Flow
- `curlx_wcsdup` computes the wide-string length, checks for size overflow, and delegates to `curlx_memdup`.
- `curlx_memdup` allocates exactly `length` bytes and copies them verbatim.
- `curlx_memdup0` allocates `length + 1` bytes, copies the payload if non-empty, and appends a trailing NUL.

## Dependencies
- Depends on `curl_setup.h`, optional `<wchar.h>`, and `curlx/strdup.h`.

## Integration Points
- Underpins Windows TCHAR duplication and many call sites that need exact-length-owned copies without assuming the source is already NUL-terminated.

## Risks
- `curlx_memdup` does not add a terminator, so callers must choose the correct helper.
- Overflow protection exists for `curlx_wcsdup` but callers still need to handle allocation failure cleanly.

## Test/Build Signals
- Windows and non-Windows builds exercise different exported surfaces.
- Good regression cases include zero-length `memdup0`, wide-string overflow boundaries, and binary data duplication.

