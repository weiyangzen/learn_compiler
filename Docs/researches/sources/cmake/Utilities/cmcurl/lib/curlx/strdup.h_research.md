# Research: sources/cmake/Utilities/cmcurl/lib/curlx/strdup.h

## Purpose
- Declares internal duplication helpers for memory blocks and strings.

## Important APIs/Data Structures
- Declares `curlx_wcsdup(const wchar_t *src)` on Windows.
- Declares `curlx_memdup(const void *src, size_t length)` and `curlx_memdup0(const char *src, size_t length)`.

## Control Flow
- No runtime logic is present in the header.
- Platform gating only affects availability of the wide-string helper.

## Dependencies
- Includes `curl_setup.h`.

## Integration Points
- Used by Windows conversion helpers, credential handling, and any code that needs exact-length memory ownership transfer.

## Risks
- The presence of both `memdup` and `memdup0` means callers must explicitly choose whether they need a NUL terminator.

## Test/Build Signals
- Header confidence comes from implementation tests and platform builds.

