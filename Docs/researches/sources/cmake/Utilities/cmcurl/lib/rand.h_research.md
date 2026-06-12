# Research: sources/cmake/Utilities/cmcurl/lib/rand.h

## Purpose
`rand.h` declares libcurl's internal random generation API for raw bytes and common token formats, while hiding debug-build argument differences behind the `Curl_rand` macro.

## Important APIs/Data Structures
- `Curl_rand_bytes` is the raw byte generator. In debug builds it accepts an extra `env_override` flag.
- `Curl_rand` is the macro wrapper that normalizes the call shape across debug and non-debug builds.
- `Curl_rand_hex` and `Curl_rand_alnum` generate NUL-terminated printable tokens.
- `Curl_win32_random` is exposed only on Windows for shared RNG usage.

## Control Flow
- The header does not implement flow, but it defines a small layering policy:
  callers should normally use `Curl_rand`, while specialized callers can request hex or alphanumeric formatting helpers.

## Dependencies
- Depends on `struct Curl_easy`, `CURLcode`, and build flags like `DEBUGBUILD` and `_WIN32`.

## Integration Points
- Used by protocol and security-related code that needs random bytes or printable IDs.
- The `Curl_rand` macro avoids scattering debug conditional arguments across call sites.

## Risks
- Debug and non-debug signatures differ internally; direct calls to `Curl_rand_bytes` must use the correct form.
- The comments document buffer-size contracts, especially for `Curl_rand_hex`, and misuse can produce argument errors.

## Test/Build Signals
- Compile-time behavior changes under `DEBUGBUILD` and `_WIN32`.
- Interface simplicity helps broad compile coverage, but there are no header-local tests.
