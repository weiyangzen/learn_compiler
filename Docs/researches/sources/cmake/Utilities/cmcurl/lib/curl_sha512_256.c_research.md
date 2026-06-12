# Research: sources/cmake/Utilities/cmcurl/lib/curl_sha512_256.c

## Purpose
- Implements SHA-512/256 hashing and exposes an HMAC adapter for digest-auth use when `CURL_DISABLE_SHA512_256` is not set.
- Prefers a TLS/backend implementation when available, with a built-in fallback implementation if OpenSSL, wolfSSL, or GnuTLS/nettle do not provide the algorithm.

## Important APIs/Data Structures
- Public entry point: `Curl_sha512_256it(...)` for one-shot hashing.
- Exports `Curl_HMAC_SHA512_256[]`, a `struct HMAC_params` descriptor with init/update/final callbacks, context size, block size, and digest size.
- Backend/fallback context type is abstracted as `Curl_sha512_256_ctx`; the local fallback uses `struct Curl_sha512_256ctx` with `H`, `buffer`, `count`, and `count_bits_hi`.

## Control Flow
- Compile-time control flow chooses an implementation in priority order: OpenSSL, wolfSSL, GnuTLS/nettle, then the local FIPS-style implementation.
- Runtime one-shot flow is `init -> update -> finish`; errors from backend init/update short-circuit and still trigger cleanup via `finish`.
- The local implementation follows the SHA-512 family structure: accumulate bytes, process complete 128-byte blocks through `Curl_sha512_256_transform`, pad/finalize with a 128-bit length field, then emit the leftmost 256 bits.

## Dependencies
- Depends on `curl_setup.h`, `curl_sha512_256.h`, and `curl_hmac.h`.
- Backend branches include OpenSSL EVP, wolfSSL SHA-512/256, or nettle `sha512_256_*` routines.

## Integration Points
- Supplies a uniform hashing/HMAC primitive to digest-auth code without exposing backend-specific APIs.
- Build configuration and TLS backend selection in `curl_setup.h` determine which branch is compiled.

## Risks
- The file has many backend-specific branches, so cross-backend parity matters; subtle differences in init/final semantics are a maintenance risk.
- The local fallback handles 128-bit bit-length accounting manually; bugs there would only appear on large inputs or edge-case padding boundaries.
- A NetBSD-specific OpenSSL workaround indicates known platform divergence around SHA-512/256 finalization.

## Test/Build Signals
- Uses `DEBUGASSERT` to validate digest/block sizes against backend expectations.
- The fallback code is structured from the FIPS algorithm steps, but no dedicated local unit-test marker is present in this file, so correctness depends on auth/hash regression coverage.

