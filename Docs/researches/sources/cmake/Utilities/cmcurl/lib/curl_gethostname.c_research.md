# Research: sources/cmake/Utilities/cmcurl/lib/curl_gethostname.c
## Purpose
Wraps `gethostname()` so curl can obtain an unqualified local hostname with deterministic test overrides. This is used by features such as NTLM and SMTP that need a local host identity.

## Important APIs/Data Structures
The exported API is `Curl_gethostname(char * const name, GETHOSTNAME_TYPE_ARG2 namelen)`. There are no custom structs; the function operates directly on the caller-provided buffer.

## Control Flow
If `HAVE_GETHOSTNAME` is absent the function simply fails. Otherwise it optionally honors the `CURL_GETHOSTNAME` environment override in debug builds, falls back to the platform `gethostname()` call, forces NUL termination, and strips any domain suffix by truncating at the first dot.

## Dependencies
The implementation depends on `curl_gethostname.h` and `curlx/strcopy.h`. Platform handling includes an Amiga-specific cast for `gethostname()`.

## Integration Points
Callers needing a local host name can use this helper instead of direct system calls and thereby inherit curl's test override behavior and host-shortening policy. The unqualified-hostname guarantee is important for authentication code that must match protocol expectations.

## Risks
Behavior differs between debug and non-debug builds because only debug builds honor `CURL_GETHOSTNAME`. The function also intentionally discards the domain portion, which may surprise callers expecting a fully qualified hostname.

## Test/Build Signals
`HAVE_GETHOSTNAME` is the primary build gate. `CURL_GETHOSTNAME` is an explicit test hook, and the comments mention NTLM exact-match verification as a motivating regression target.
