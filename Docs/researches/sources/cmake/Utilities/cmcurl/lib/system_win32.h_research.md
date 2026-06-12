# Research: sources/cmake/Utilities/cmcurl/lib/system_win32.h

## Purpose
Declares Win32-specific global initialization hooks and exposes a timer-frequency symbol used elsewhere in curl's Windows support code.

## Important APIs/Data Structures
- `extern LARGE_INTEGER Curl_freq;`
- `CURLcode Curl_win32_init(long flags);`
- `void Curl_win32_cleanup(long init_flags);`
- On non-Windows builds, `Curl_win32_init(x)` is replaced with `CURLE_OK`.

## Control Flow
- The header itself has no runtime flow.
- Its preprocessor structure makes Windows global init explicit on `_WIN32` and a stub success path elsewhere.

## Dependencies
- Includes `curl_setup.h`.
- Uses `_WIN32` to expose real declarations only on Windows.

## Integration Points
- Included by callers of curl's global initialization layer.
- The non-Windows macro keeps higher-level initialization code portable without extra `#ifdef`s at each call site.

## Risks
- `Curl_win32_cleanup()` has no non-Windows stub in this header, so callers typically need their own build-aware usage or a different abstraction layer.
- The visible `Curl_freq` symbol creates a shared global dependency for Windows timing code.

## Test/Build Signals
- Primary build signal is `_WIN32`.
- No tests or inline checks are present.
