# Research: sources/cmake/Utilities/cmcurl/lib/curlx/version_win32.h

## Purpose
Declares the Windows version-checking interface and the enums that describe comparison semantics and Windows platform families.

## Important APIs/data structures
- `VersionCondition`: `VERSION_LESS_THAN`, `VERSION_LESS_THAN_EQUAL`, `VERSION_EQUAL`, `VERSION_GREATER_THAN_EQUAL`, `VERSION_GREATER_THAN`.
- `PlatformIdentifier`: `PLATFORM_DONT_CARE`, `PLATFORM_WINDOWS`, `PLATFORM_WINNT`.
- `curlx_verify_windows_init()`: initialization hook, or a no-op macro on UWP.
- `curlx_verify_windows_version(...)`: exported boolean predicate for version/platform matching.

## Control flow
- No runtime control flow in the header.
- Compile-time flow selects either a real initializer declaration or `#define curlx_verify_windows_init() Curl_nop_stmt` for UWP builds.

## Dependencies
- `curl_setup.h` for platform detection, `bool`, and Windows-related macros.
- Paired implementation in [`version_win32.c`](sources/cmake/Utilities/cmcurl/lib/curlx/version_win32.c).

## Integration points
- Included by Windows support code that needs version-aware branching.
- Forms the type contract consumed by `version_win32.c` and any callers in Win32 initialization or feature gating.

## Risks
- Header is `_WIN32`-guarded; code that assumes symbols exist on all platforms will fail to compile.
- The UWP macro replacement means callers cannot rely on the initializer being an addressable function.

## Test/build signals
- Build behavior changes on `_WIN32` and `CURL_WINDOWS_UWP`.
- This header is thin; most verification comes from consumers compiling cleanly against the declared enums and prototypes.
