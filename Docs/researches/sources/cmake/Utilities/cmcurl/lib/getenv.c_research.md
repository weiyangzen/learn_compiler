# Research: sources/cmake/Utilities/cmcurl/lib/getenv.c

## Purpose
Provides curl’s owned-string wrapper around environment-variable lookup, abstracting platform differences and ensuring callers receive heap-allocated copies or `NULL`.

## Important APIs/Data Structures
- `char *curl_getenv(const char *variable)`
  - returns a newly allocated string on success
  - returns `NULL` for missing, empty, unsupported, or allocation-failure cases

## Control Flow
- UWP / PlayStation builds:
  - environment access is treated as unavailable
  - function ignores the input and returns `NULL`
- Windows desktop builds:
  - uses `GetEnvironmentVariableA` rather than CRT `getenv()` to reflect process updates more reliably
  - loops, reallocating the buffer until the returned size fits
  - rejects empty values, exact-buffer or oversized returns, and allocation failures
- Other platforms:
  - calls standard `getenv()`
  - duplicates only non-empty values with `curlx_strdup`

## Dependencies
- `curl_setup.h`
- Platform APIs and macros such as `_WIN32`, `CURL_WINDOWS_UWP`, `GetEnvironmentVariableA`
- `curlx_realloc`, `curlx_free`, `curlx_strdup`

## Integration Points
- Any curl subsystem reading environment-driven configuration can call this helper and uniformly own the returned string.
- The Windows-specific implementation shields higher layers from CRT visibility quirks.

## Risks
- Empty variables are treated the same as missing variables, which matches curl’s desired semantics but discards information callers might otherwise want.
- The Windows loop is bounded by a hard max derived from MS CRT behavior; if platform assumptions change, very large variables could misbehave.

## Test/Build Signals
- Good validation signals include platform-specific tests for:
  - present variable
  - missing variable
  - empty variable
  - Windows resize path
- Build behavior differs materially by platform macro, so cross-platform compile coverage matters.
