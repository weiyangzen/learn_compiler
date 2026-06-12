# Research: sources/cmake/Utilities/cmcurl/lib/curlx/version_win32.c

## Purpose
Implements Windows-version probing for cmcurl on `_WIN32`. It hides the details of choosing between `RtlVerifyVersionInfo` and `VerifyVersionInfoW`, and it works around Windows manifest-dependent version reporting by preferring the `ntdll` entry point when available.

## Important APIs/data structures
- `curlx_verify_windows_init()`: resolves `RtlVerifyVersionInfo` from `ntdll` and caches the function pointer in `s_pRtlVerifyVersionInfo`.
- `curlx_verify_windows_version(...)`: main predicate that checks major/minor/build/platform against a `VersionCondition`.
- `struct OUR_OSVERSIONINFOEXW`: local ABI-compatible struct used with both Windows verification APIs.
- `RTLVERIFYVERSIONINFO_FN`: function-pointer typedef for the native `RtlVerifyVersionInfo` entry point.

## Control flow
- `curlx_verify_windows_init()` runs once during Windows startup and stores the optional native verifier function.
- `curlx_verify_windows_version()` splits into two build paths.
- On `CURL_WINDOWS_UWP`, it cannot query the running OS, so it compares `_WIN32_WINNT` against the requested version and rejects `PLATFORM_WINDOWS` because UWP is treated as NT.
- On desktop Windows, it maps the high-level `VersionCondition` enum to `VER_*` comparison flags, fills `OUR_OSVERSIONINFOEXW`, and builds the condition mask with `VerSetConditionMask`.
- It compares major/minor/service-pack first through `RtlVerifyVersionInfo` when present, else `VerifyVersionInfoW`.
- If a build number was requested and the major/minor comparison matched, it performs a second explicit build-number check because the Windows API does not compare build numbers hierarchically with major/minor.

## Dependencies
- Windows APIs and constants from `curl_setup.h`: `GetProcAddress`, `GetModuleHandle`, `VerSetConditionMask`, `VerifyVersionInfoW`, `VER_*`, `_WIN32_WINNT`.
- Types/enums declared in [`version_win32.h`](sources/cmake/Utilities/cmcurl/lib/curlx/version_win32.h).
- `CURLX_FUNCTION_CAST` from `warnless.h` indirectly via setup headers/macros.

## Integration points
- Called from Windows-specific global initialization paths to prepare version checks.
- Used by other Windows support code when feature behavior depends on OS version or platform family.
- Header-level enums provide a shared contract for the rest of the library’s Windows compatibility logic.

## Risks
- UWP logic is intentionally approximate; it infers runtime support from compile target rather than the actual running OS.
- Build-number comparison uses a recursive equality probe on major/minor, which is correct but subtle and easy to break if conditions are refactored.
- Behavior depends on Windows API availability and correct struct layout compatibility.

## Test/build signals
- Entire file is gated by `_WIN32`; non-Windows builds exclude it.
- `CURL_WINDOWS_UWP` changes semantics materially and should be treated as a separate build mode.
- Clang 16+ diagnostic suppression around function-pointer casting indicates known compiler sensitivity during builds.
