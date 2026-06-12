# Research: sources/cmake/Utilities/cmcurl/lib/curl_fnmatch.h
## Purpose
Declares curl's glob-style pattern-matching interface and its normalized return codes. It provides a curl-owned contract independent of whether matching is implemented internally or delegated to libc.

## Important APIs/Data Structures
The header defines `CURL_FNMATCH_MATCH`, `CURL_FNMATCH_NOMATCH`, and `CURL_FNMATCH_FAIL`, then declares `Curl_fnmatch(void *ptr, const char *pattern, const char *string)`. There are no structs.

## Control Flow
No runtime logic is present here. Callers receive a three-valued result and can treat matching and failure distinctly without depending on platform `fnmatch()` constants.

## Dependencies
The header is almost standalone and intentionally minimal. Its semantics are implemented in `curl_fnmatch.c`.

## Integration Points
FTP wildcard or filename-selection logic can use this API regardless of build platform. The unused `void *ptr` keeps the signature aligned with broader callback conventions inside curl.

## Risks
The interface abstracts over two implementations with potentially different corner cases: curl's fallback and libc `fnmatch()`. Callers must be prepared for `FAIL`, not just match/no-match.

## Test/Build Signals
The header comments explicitly document unsupported Unicode behavior and supported pattern features, which serve as an informal spec. Builds with and without system `fnmatch()` should still satisfy the same visible contract.
