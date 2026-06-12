# Research: sources/cmake/Utilities/cmcurl/lib/vtls/hostcheck.h

## Purpose
This header exposes curl's certificate hostname-matching helper for the TLS backends that need manual host verification logic. It is the minimal public contract for `hostcheck.c`.

## Important APIs/Data Structures
- `bool Curl_cert_hostcheck(const char *match, size_t matchlen, const char *hostname, size_t hostlen)`: compares a certificate name against a target hostname and returns `TRUE` when they match under curl's wildcard rules.

There are no public structs, enums, or macros beyond the function declaration.

## Control Flow
The header contains no executable logic. Its implied usage is straightforward:
1. Extract a candidate certificate name and its length.
2. Extract the target hostname and its length.
3. Call `Curl_cert_hostcheck()` and branch on the boolean result.

Because lengths are explicit, the API supports callers that work with non-NUL-terminated certificate fields.

## Dependencies
- Includes `curl_setup.h`.
- Visible only when `USE_OPENSSL` or `USE_SCHANNEL` is defined, matching the implementation.

## Integration Points
- OpenSSL and Schannel verification code can include this header to reuse the shared hostname-matching policy.
- The function signature is backend-agnostic enough to support SAN/CN parsing code that operates on raw spans rather than copied strings.

## Risks
- The interface is intentionally narrow and exposes only a boolean result, so callers cannot distinguish exact-match, wildcard-match, or invalid-input cases without duplicating logic.
- Length-based parameters are powerful but easy to misuse if callers pass mismatched buffers and lengths.
- The compile guard means other backends cannot depend on this helper unless their build flags are expanded.

## Test/Build Signals
- Successful compilation under OpenSSL or Schannel builds confirms the expected hostname-check interface is available.
- The absence of inline logic means behavior is entirely in `hostcheck.c`; tests should target the implementation rather than the header.
