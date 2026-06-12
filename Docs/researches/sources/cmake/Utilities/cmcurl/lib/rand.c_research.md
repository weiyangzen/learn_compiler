# Research: sources/cmake/Utilities/cmcurl/lib/rand.c

## Purpose
`rand.c` provides libcurl's internal random byte generation utilities, including raw bytes, hexadecimal strings, and alphanumeric tokens. It prefers cryptographically strong randomness when TLS or platform RNG APIs are available and falls back to a weak generator otherwise.

## Important APIs/Data Structures
- `Curl_rand_bytes` is the core entry point for arbitrary random bytes.
- `Curl_rand_hex` converts random bytes to a NUL-terminated hex string buffer.
- `Curl_rand_alnum` produces NUL-terminated alphanumeric tokens.
- `Curl_win32_random` exposes the Windows RNG helper shared with Schannel.
- Internal helpers are `weak_random` and `randit`; `randit` also honors the debug-only `CURL_ENTROPY` override.

## Control Flow
- `Curl_rand_bytes` repeatedly requests `unsigned int` chunks from `randit` and shifts them into the caller's byte buffer.
- `randit` first checks the debug entropy override path when enabled. Otherwise it delegates to `Curl_ssl_random` under `USE_SSL` or to `weak_random` without TLS support.
- `weak_random` attempts Windows RNG or `arc4random` first; failing that, it seeds and advances a simple linear-congruential generator using current time and logs a warning.
- `Curl_rand_hex` validates that the destination length is odd and small enough for its stack buffer, generates binary bytes, then hex-encodes them.
- `Curl_rand_alnum` repeatedly samples random integers until they fall within an unbiased modulus range and maps them into the alphanumeric table.

## Dependencies
- Uses `vtls/vtls.h` for strong randomness, `escape.h` for `Curl_hexencode`, and `curl_trc.h` for warnings/debug messages.
- Platform-specific dependencies include Windows `bcrypt.h`, optional `arc4random`, and `arpa/inet.h` for byte-order handling in debug overrides.

## Integration Points
- Callers throughout libcurl can use these helpers for protocol tokens, boundaries, and identifiers without caring about the available RNG backend.
- The Windows RNG helper is shared outside this file with Schannel TLS code.

## Risks
- Builds without TLS and without a system RNG fall back to deliberately weak entropy. That is acceptable for some uses but dangerous if a caller assumes cryptographic strength.
- Debug overrides (`CURL_ENTROPY`) intentionally make output deterministic; this is valuable for testing but must never leak into production assumptions.
- `Curl_rand_hex` has strict buffer shape requirements; callers must supply an odd-sized buffer that includes room for the terminator.

## Test/Build Signals
- Behavior is heavily build-sensitive: `USE_SSL`, `_WIN32`, `HAVE_ARC4RANDOM`, and `DEBUGBUILD` all change the active path.
- Runtime warning `using weak random seed` is a direct signal that the build/runtime is on the fallback path.
- No `UNITTEST` hooks are present, but debug overrides make deterministic testing feasible.
