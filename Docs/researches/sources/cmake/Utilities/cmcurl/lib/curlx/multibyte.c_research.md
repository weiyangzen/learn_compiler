# Research: sources/cmake/Utilities/cmcurl/lib/curlx/multibyte.c

## Purpose
- Implements UTF-8/wide-character conversion helpers for Windows Unicode builds.

## Important APIs/Data Structures
- Exposes `curlx_convert_UTF8_to_wchar` and `curlx_convert_wchar_to_UTF8`.
- Uses allocator macros from `curl_setup.h` and the `wchar_t`/UTF-8 conversion routines in Win32.

## Control Flow
- Compiled only for `_WIN32 && UNICODE`.
- Each function first queries the required output size with `MultiByteToWideChar` or `WideCharToMultiByte`, allocates the destination buffer, then performs the real conversion; failed second-stage conversions free the buffer and return `NULL`.

## Dependencies
- Depends on `curl_setup.h` and `curlx/multibyte.h`.
- Uses Windows kernel conversion APIs.

## Integration Points
- Supports Windows path and credential code such as `curlx/fopen.c` and `curl_sspi.c`, allowing those modules to accept UTF-8 external input while working with TCHAR/wchar APIs internally.

## Risks
- Only exists in Unicode Windows builds; other configurations use macro aliases from the header instead.
- Conversion failure returns `NULL` with no richer error code, so callers must handle it as an allocation/conversion failure bucket.

## Test/Build Signals
- Windows Unicode build coverage is required to exercise this file at all.
- Key signals are round-trip conversion tests and invalid UTF-8 handling behavior.

