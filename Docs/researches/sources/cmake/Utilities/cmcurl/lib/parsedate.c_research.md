# Research: sources/cmake/Utilities/cmcurl/lib/parsedate.c

## Purpose
`parsedate.c` parses HTTP- and mail-style date strings into `time_t`. It supports multiple legacy formats, named and numeric time zones, compact numeric forms, and overflow-aware conversion for both the public `curl_getdate` API and internal callers.

## Important APIs/Data Structures
- `Curl_wkday[]` and `Curl_month[]` expose abbreviated weekday/month names used here and by other code.
- `struct tzinfo` maps timezone tokens to minute offsets.
- `struct when` is the parser's intermediate representation for weekday, month, day, time, year, and timezone offset.
- `parsedate` is the internal parser; `curl_getdate` is the public API wrapper; `Curl_getdate_capped` is the internal capped variant.
- Helpers like `checkday`, `checkmonth`, `checktz`, `match_time`, `datenum`, `datestring`, `datecheck`, `time2epoch`, `tzadjust`, and `mktimet` do token recognition and normalization.

## Control Flow
- Parsing starts by zeroing a `struct when` to all `-1` values with `initwhen`.
- `parsedate` loops through up to six date parts, skipping separators, routing alphabetic tokens through `datestring` and numeric tokens through `datenum`.
- `datestring` classifies tokens as weekday, month, or timezone names. `datenum` handles time forms, year/month/day positions, two-digit year expansion, compact `YYYYMMDD`, and signed RFC 822 numeric timezone offsets.
- `datecheck` validates mandatory fields and value ranges; missing time fields default to zero.
- `time2epoch` converts normalized calendar fields to seconds since the Unix epoch in GMT semantics; `tzadjust` then applies timezone correction.
- `mktimet` guards the final cast into `time_t`, returning `PARSEDATE_LATER` or `PARSEDATE_SOONER` on overflow or underflow.
- `curl_getdate` treats anything but `PARSEDATE_OK` as failure and returns `-1`; `Curl_getdate_capped` only treats syntax failure as an error and preserves capped boundary values.

## Dependencies
- Uses `curlx/strparse.h` and `curlx/strcopy.h` for bounded parsing helpers.
- Relies on libcurl portability macros such as `ISALNUM`, `ISDIGIT`, `curl_strnequal`, `CURL_OFF_T_MAX`, `TIME_T_MAX`, and build probes like `HAVE_TIME_T_UNSIGNED`.

## Integration Points
- `curl_getdate` is a public-facing API used by callers needing RFC-ish date parsing.
- `Curl_getdate_capped` gives internal code a safer option when "too late" should clamp instead of fail.
- `Curl_wkday` and `Curl_month` are shared constants, not parser-private data.

## Risks
- The parser intentionally accepts many nonstandard layouts; this improves compatibility but raises the chance of ambiguous interpretation.
- Two-digit year expansion is policy-driven (`>70` maps to 1900s, otherwise 2000s) and may surprise callers expecting stricter handling.
- Leap-second acceptance (`sec <= 60`) is lenient, but the rest of the conversion path is simple epoch arithmetic rather than a full civil-time library.
- When parse-date support is disabled, the stubbed internal `parsedate` returns success with zero, so call-site expectations must follow the build configuration.

## Test/Build Signals
- `Curl_wkday` and `Curl_month` are compiled when parse-date support, FTP, FILE, or GnuTLS consumers need them.
- Full parser logic is excluded under `CURL_DISABLE_PARSEDATE`; a stub remains to satisfy link requirements.
- Overflow behavior is explicitly build-sensitive through `SIZEOF_TIME_T` and `HAVE_TIME_T_UNSIGNED`.
- The file has no `UNITTEST` entry points, but its behavior is tightly specified by the comments and public API contract.
