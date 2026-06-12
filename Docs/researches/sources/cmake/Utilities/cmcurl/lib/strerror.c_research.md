# Research: sources/cmake/Utilities/cmcurl/lib/strerror.c

## Purpose
Maps curl error/status enums and Windows SSPI failures to human-readable strings without depending on external lookup tables.

## Important APIs/Data Structures
- `curl_easy_strerror()`, `curl_multi_strerror()`, `curl_share_strerror()`, and `curl_url_strerror()` convert public libcurl error codes into strings.
- `Curl_sspi_strerror()` is a Windows-only helper that formats `SECURITY_STATUS` values and preserves `errno` and `GetLastError()`.
- Uses large `switch` statements intentionally instead of tables so compiler warnings catch missing enum cases.

## Control Flow
- In verbose builds, each public strerror function returns a specific descriptive string per enum case and falls back to `"Unknown error"`.
- In non-verbose builds, each function collapses to a trivial `"No error"` or `"Error"` result.
- `Curl_sspi_strerror()` first maps well-known SSPI constants to symbolic names, then optionally appends the WinAPI message text.

## Dependencies
- Includes `curlx/winapi.h`, `curlx/strcopy.h`, and optionally `curl_sspi.h`.
- `Curl_sspi_strerror()` depends on Windows APIs and `curlx_get_winapi_error()`.

## Integration Points
- Used by libcurl callers directly through the public `curl_*_strerror()` APIs.
- Internal Windows-authentication code such as `socks_sspi.c` uses `Curl_sspi_strerror()` for detailed diagnostics.
- The error-string layer also influences `failf()` and verbose troubleshooting quality across the library.

## Risks
- Because the mapping is manual, new enum values require updates here to avoid regressing to generic text.
- Non-verbose builds intentionally sacrifice detail; downstream debugging quality depends on compile configuration.
- `Curl_sspi_strerror()` must preserve ambient error state correctly, or calling it could create hard-to-trace side effects.

## Test/Build Signals
- Behavior changes significantly with `CURLVERBOSE`.
- Windows SSPI helper code is compiled only under `USE_WINDOWS_SSPI`.
- The comments explicitly note the switch-based design is meant to let `-Wall` reveal missing enum coverage.
