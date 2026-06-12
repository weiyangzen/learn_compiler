# Research: sources/cmake/Utilities/cmcurl/lib/curlx/snprintf.h

## Purpose
- Declares the raw formatting helper and chooses the `SNPRINTF` macro target appropriate for the current build mode.

## Important APIs/Data Structures
- Declares `curlx_win32_snprintf(...)` on Windows.
- Defines `SNPRINTF` as `curlx_win32_snprintf`, native `snprintf`, or `curl_msnprintf` depending on `_WIN32` and `WITHOUT_LIBCURL`.

## Control Flow
- Entire behavior is compile-time selection.
- The main branch point is whether the build is inside libcurl proper or in auxiliary/test code.

## Dependencies
- Includes `curl_setup.h` and, in libcurl builds, `<curl/mprintf.h>`.

## Integration Points
- Used by helpers like `inet_ntop.c` and `strerr.c` that want a formatting primitive without caring which formatter backend the build provides.

## Risks
- Different builds get different implementations and potentially different formatting edge behavior.
- Macro indirection can obscure which formatter is active in a given binary.

## Test/Build Signals
- Requires both `WITHOUT_LIBCURL` and normal libcurl builds for full coverage.
- No runtime tests are declared in the header.

