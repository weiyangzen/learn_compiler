# Research: sources/cmake/Utilities/cmcurl/lib/vtls/hostcheck.c

## Purpose
This file implements hostname-versus-certificate-name matching for the OpenSSL and Schannel backends. Its job is to decide whether a presented certificate name matches the target host while enforcing curl's wildcard rules and IP-address restrictions.

## Important APIs/Data Structures
- `Curl_cert_hostcheck(const char *match, size_t matchlen, const char *hostname, size_t hostlen)`: exported entry point that returns `TRUE` on match.
- Internal helpers:
  - `pmatch()`: exact-length, case-insensitive string compare without requiring NUL termination.
  - `hostmatch()`: RFC 6125-inspired wildcard matcher implementing curl's policy.
- No complex data structures; the file is purely string-processing logic.

## Control Flow
Callers enter through `Curl_cert_hostcheck()`. The function first rejects empty `match` or `hostname` inputs, then delegates to `hostmatch()`.

`hostmatch()` normalizes both strings by stripping trailing dots. It then checks whether the pattern starts with `"*."`. If not, it falls back to `pmatch()` for a plain exact-name comparison.

For wildcard patterns, the function rejects IP-number hosts and hostnames starting with a dot. It then enforces a minimum wildcard scope by requiring at least two dots in the pattern; otherwise it refuses the wildcard interpretation and again falls back to exact comparison. When the pattern qualifies, it finds the first label boundary in the hostname and compares everything after the first hostname label to everything after the wildcard label in the pattern. That means only leftmost whole-label wildcards are accepted, not partial-label forms like `a*` or `*b`.

## Dependencies
- Compiled only for `USE_OPENSSL` or `USE_SCHANNEL`.
- Uses `curl_setup.h`, `vtls/hostcheck.h`, `hostip.h`, and `curl_memrchr.h`.
- Relies on `Curl_host_is_ipnum()` to prevent wildcard matching against IP literals.
- Uses standard memory/string helpers such as `memchr`, `memrchr`, and `strncmp`.

## Integration Points
- OpenSSL and Schannel hostname verification code can call `Curl_cert_hostcheck()` instead of embedding ad hoc wildcard logic.
- The implementation centralizes curl's policy choice around RFC 6125-inspired matching and trailing-dot normalization.
- The function is isolated enough to be reused anywhere the TLS layer needs manual certificate hostname checks.

## Risks
- This file deliberately implements a policy subset, not a generic pattern matcher. Callers must not assume support for partial wildcards or non-DNS name forms.
- Matching behavior depends on `Curl_host_is_ipnum()`. Any bug there would directly affect the wildcard ban for IP literals.
- The logic is case-insensitive and trailing-dot-normalizing, which is correct for DNS names but should not be reused for arbitrary identifiers.
- The fallback to exact comparison for patterns with too few dots can be surprising if a caller expects `"*.com"`-style matching.

## Test/Build Signals
- A source comment explicitly references `@unittest: 1397`, which is the strongest local signal that this matching behavior has targeted unit coverage.
- The compile guard shows that this implementation is not universal across all TLS backends.
- The comments cite RFC 6125 section 6.4.3 and document extra normalization behavior, which provides a clear behavioral contract for tests.
