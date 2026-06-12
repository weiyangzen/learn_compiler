# Research: sources/cmake/Utilities/cmcurl/lib/curlx/multibyte.h

## Purpose
- Defines the Windows multibyte/TCHAR conversion surface and a union helper used to reinterpret TCHAR buffers as byte-oriented SSPI fields.

## Important APIs/Data Structures
- In Unicode Windows builds, declares `curlx_convert_UTF8_to_wchar` and `curlx_convert_wchar_to_UTF8`, and aliases `curlx_convert_UTF8_to_tchar` / `curlx_convert_tchar_to_UTF8` to those functions.
- In non-Unicode Windows builds, maps those conversions to `curlx_strdup`.
- Defines `xcharp_u`, a union whose exact members differ between Unicode and non-Unicode builds but always allow TCHAR and byte-pointer views of the same allocation.

## Control Flow
- Entire behavior is compile-time and Windows-only.
- `UNICODE` selects between true encoding conversion and simple duplication semantics.

## Dependencies
- Includes `curl_setup.h`.

## Integration Points
- Used by Windows-specific code that wants to stay mostly agnostic to Unicode vs ANSI TCHAR builds, notably SSPI and file/path wrappers.

## Risks
- In non-Unicode builds the “conversion” is just duplication, so callers implicitly trust that incoming bytes are already in a compatible encoding.
- The union-based reinterpretation is convenient but depends on caller discipline around the active pointer type.

## Test/Build Signals
- Requires separate ANSI and Unicode Windows builds for full coverage.
- No direct tests are referenced in the header.

