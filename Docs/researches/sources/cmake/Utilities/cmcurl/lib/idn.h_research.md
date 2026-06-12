# Research: sources/cmake/Utilities/cmcurl/lib/idn.h

## Purpose
`idn.h` declares the internal IDN conversion helpers and selects the presence or absence of IDN support at compile time.

## Important APIs/Data Structures
- `Curl_is_ASCII_name(const char *hostname)`: ASCII fast-path predicate.
- `Curl_idnconvert_hostname(struct hostname *host)`: main hostname conversion hook.
- Under `USE_IDN`:
  - `Curl_free_idnconverted_hostname(struct hostname *host)`
  - `Curl_idn_decode(const char *input, char **output)`
  - `Curl_idn_encode(const char *puny, char **output)`
- Without IDN support, `Curl_free_idnconverted_hostname` becomes a no-op macro and `Curl_idn_decode` becomes a stub macro expression.

## Control Flow
- The header's main logic is compile-time selection: either expose real conversion APIs or collapse most of them into macros when no backend is configured.
- `Curl_idnconvert_hostname()` remains declared regardless, which lets callers invoke a unified conversion hook even in no-IDN builds.

## Dependencies
- Relies on `struct hostname` from surrounding internal headers, though it does not include `urldata.h` directly.
- Feature selection is based on `USE_LIBIDN2`, `USE_WIN32_IDN`, and `USE_APPLE_IDN`.

## Integration Points
- Used by URL/hostname handling code that wants one internal abstraction over multiple platform IDN backends.
- The fallback macros reduce call-site `#ifdef` use by making cleanup and decode calls compile away when unsupported.

## Risks
- The fallback macro `#define Curl_idn_decode(x) NULL` is intentionally coarse and differs from the real function signature, so callers must avoid using it in contexts that expect the full two-argument form unless another guard is present.
- Because the header hides backend diversity behind one surface, platform-specific behavior differences are easy to overlook in tests.

## Test/Build Signals
- `USE_IDN` is synthesized in this header from backend feature macros.
- Successful builds should verify both enabled-backend behavior and macro fallback behavior in no-IDN configurations.
