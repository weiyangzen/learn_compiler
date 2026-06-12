# Research: sources/cmake/Utilities/cmcurl/lib/parsedate.h

## Purpose
`parsedate.h` is the narrow interface for libcurl date parsing helpers. It exports shared month/weekday name tables and the internal capped parsing entry point.

## Important APIs/Data Structures
- `extern const char * const Curl_wkday[7]` exposes abbreviated weekday names.
- `extern const char * const Curl_month[12]` exposes abbreviated month names.
- `int Curl_getdate_capped(const char *p, time_t *tp)` parses a date and clamps oversized results to `TIME_T_MAX` instead of treating them as hard failure.

## Control Flow
- The header contains no executable control flow. Its main role is to separate shared parsing constants and the capped parser declaration from the implementation in `parsedate.c`.

## Dependencies
- Implicitly depends on `time_t` and the implementation in `parsedate.c`.
- Callers also depend on the public `curl_getdate` symbol defined outside this header.

## Integration Points
- FTP, FILE, and other code can reuse `Curl_wkday` and `Curl_month` without duplicating string tables.
- Internal code can choose `Curl_getdate_capped` when boundary clamping is preferable to `curl_getdate`'s `-1` failure behavior.

## Risks
- The header is minimal, so behavior is mostly hidden in the implementation; callers must know that `Curl_getdate_capped` returns nonzero only for parse failure, not for positive overflow.
- Because it exposes shared string tables, any future change to abbreviations would affect multiple consumers.

## Test/Build Signals
- The declarations are stable, but actual symbol availability depends on the relevant build guards in `parsedate.c`.
- There are no header-local tests; validation comes from implementation tests and from downstream compile/link usage.
