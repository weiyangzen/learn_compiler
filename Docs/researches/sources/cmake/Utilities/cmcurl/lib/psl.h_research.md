# Research: sources/cmake/Utilities/cmcurl/lib/psl.h

## Purpose
`psl.h` declares libcurl's optional Public Suffix List cache interface and provides no-op fallbacks when libpsl support is not compiled in.

## Important APIs/Data Structures
- `PSL_TTL` defines a 72-hour refresh lifetime for cached PSL data.
- `struct PslCache` stores the current PSL pointer, its expiry time, and a `dynamic` ownership bit.
- `Curl_psl_use`, `Curl_psl_release`, and `Curl_psl_destroy` are declared under `USE_LIBPSL`.
- When libpsl is absent, the header substitutes macros that return `NULL` or do nothing.

## Control Flow
- No implementation logic lives here, but the conditional declarations establish two build-time flows:
  real shared-cache management when `USE_LIBPSL` is enabled, or compile-time stubs otherwise.

## Dependencies
- Requires `<libpsl.h>` under `USE_LIBPSL`.
- Uses `struct Curl_easy` and bitfield macros from libcurl's core headers.

## Integration Points
- Lets higher-level code write against a uniform API regardless of whether PSL support is enabled.
- The stub macros keep call sites simple by avoiding scattered `#ifdef USE_LIBPSL` checks.

## Risks
- The lock/ownership behavior of `Curl_psl_use` is not visible in the declaration, so misuse is possible if callers do not know the implementation contract.
- Stub macros can hide feature absence until runtime behavior differs, especially in cookie/domain validation paths.

## Test/Build Signals
- Strong build signal through the `USE_LIBPSL` guard.
- Interface compatibility is enforced both in real and stub configurations because the same calls compile either way.
