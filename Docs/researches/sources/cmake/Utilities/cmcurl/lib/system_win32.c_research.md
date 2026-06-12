# Research: sources/cmake/Utilities/cmcurl/lib/system_win32.c

## Purpose
Handles libcurl's Win32-specific global initialization and cleanup, including Winsock startup, optional lwIP startup, SSPI global setup, and timer/version helper initialization.

## Important APIs/Data Structures
- `Curl_win32_init(long flags)` performs conditional global setup and returns `CURLE_FAILED_INIT` or another `CURLcode` on failure.
- `Curl_win32_cleanup(long init_flags)` undoes the initialization sequence.
- Uses standard Win32/Winsock types such as `WSADATA` and `WORD`.

## Control Flow
- If `CURL_GLOBAL_WIN32` is requested, the function initializes Winsock 2.2 or `lwip_init()` depending on build configuration.
- When SSPI is enabled, it calls `Curl_sspi_global_init()` after socket setup.
- Regardless of socket flag, it finishes by calling `curlx_verify_windows_init()` and `curlx_now_init()`.
- Cleanup runs SSPI cleanup first, then `WSACleanup()` when the Win32 flag was used.

## Dependencies
- Compiles only under `_WIN32`.
- Depends on `curl_sspi.h`, `curlx/timeval.h`, and `curlx/version_win32.h`.
- Conditional branches depend on `USE_WINSOCK`, `USE_LWIPSOCK`, and `USE_WINDOWS_SSPI`.

## Integration Points
- This is part of curl's global init/cleanup path rather than per-transfer logic.
- Correct initialization here underpins socket use, SSPI authentication, and timekeeping on Windows builds.

## Risks
- Partial initialization failures must be cleaned up carefully; this file explicitly calls `WSACleanup()` on version mismatch.
- The optional/required distinction around `CURL_GLOBAL_WIN32` means callers can influence which parts initialize, so misuse at the API boundary can leave Winsock unavailable.

## Test/Build Signals
- Entire implementation is guarded by `_WIN32`.
- Build-time behavior varies with `USE_WINSOCK`, `USE_LWIPSOCK`, and `USE_WINDOWS_SSPI`.
- No unit-test annotations are present.
