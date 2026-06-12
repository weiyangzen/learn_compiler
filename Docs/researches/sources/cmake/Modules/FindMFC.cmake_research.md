# Research: sources/cmake/Modules/FindMFC.cmake

## Purpose
`FindMFC.cmake` detects whether the Microsoft Foundation Classes are usable in the current Windows compiler environment. Instead of locating headers and libraries separately, it answers the practical build question: can a small MFC translation unit compile here?

## Important APIs/Data Structures
The public result is `MFC_FOUND`. Internally, the key state variables are `MFC_ATTEMPT_TRY_COMPILE`, the cached `MFC_HAVE_MFC`, `CHECK_INCLUDE_FILE_VAR` set to `afxwin.h`, and the generated `_CIF_SOURCE_CONTENT` used as the test translation unit.

## Control Flow
The module begins pessimistically with `MFC_FOUND` set to `NO`. It only attempts detection for native Windows builds that are not UNIX, Borland, or MinGW. When detection is allowed and no cached answer exists, it reads `CheckIncludeFile.cxx.in` from CMake’s own modules, substitutes the desired header name, and performs two `try_compile()` calls. The first uses `CMAKE_MFC_FLAG=2` plus `_AFXDLL` to test shared MFC. If that fails, it retries with `CMAKE_MFC_FLAG=1` to test static MFC. The result is cached in `MFC_HAVE_MFC`, reported through `message(CHECK_START/PASS/FAIL)`, and then converted into `MFC_FOUND`.

## Dependencies
It depends on `try_compile()`, CMake’s `CheckIncludeFile.cxx.in` template, and a Visual Studio-style environment that understands `CMAKE_MFC_FLAG`.

## Integration Points
Downstream projects typically respond by setting `CMAKE_MFC_FLAG` appropriately on their real targets once `MFC_FOUND` is true. The module is intentionally binary in its output and does not create imported targets or publish include paths.

## Risks
The module conflates “MFC headers and toolchain are installed” with “the exact MFC flavor my project wants is available,” even though it probes shared and static modes separately. It is also completely irrelevant outside native Windows/MSVC-like environments. Because the result is cached, environment changes can be masked until the cache is cleared.

## Test/Build Signals
The strongest signal is the `try_compile()` result against `afxwin.h`, first in shared mode and then in static mode. The emitted check messages are the main diagnostic feedback.
