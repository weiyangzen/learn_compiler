# Research: sources/cmake/Utilities/cmcurl/lib/curl_range.c
## Purpose
Parses curl's internal byte-range string and converts it into request-state offsets for FTP and FILE transfers. It translates textual range syntax into `resume_from` and `maxdownload` values used later by protocol code.

## Important APIs/Data Structures
The only exported API is `Curl_range(struct Curl_easy *data)`. It mutates fields under `data->state` and `data->req`, especially `use_range`, `range`, `resume_from`, and `maxdownload`.

## Control Flow
If range use is enabled and a range string exists, the function parses the leading number, requires a dash separator, and then handles three cases: `X-` for open-ended resumes, `-Y` for trailing-byte requests, and `X-Y` for bounded ranges. Invalid syntax, reversed ranges, and overflow-like edge cases return `CURLE_RANGE_ERROR`; otherwise the request-state fields are updated and debug messages are emitted.

## Dependencies
The implementation depends on `curl_range.h`, `curl_trc.h`, and `curlx/strparse.h`. It only compiles when either FTP or FILE support is enabled.

## Integration Points
Higher-level transfer setup calls this before protocol-specific range handling, letting later code consume normalized numeric fields instead of reparsing the original string. Its behavior therefore directly influences resume and partial-download semantics.

## Risks
The parser is intentionally simple and only accepts a single range expression. It also stores some semantics in signed values such as negative `resume_from` for suffix ranges, so downstream code must interpret those conventions correctly.

## Test/Build Signals
The build gate is `!CURL_DISABLE_FTP || !CURL_DISABLE_FILE`. Useful tests include `X-`, `-Y`, `X-Y`, `-0`, `from > to`, missing dash, and maximum-value boundary cases.
