# Research: sources/cmake/Utilities/cmcurl/lib/curl_sha256.h

## Purpose
- Declares the SHA-256 hashing interface used by authentication, AWS signing, SSH, and SSL-related code when those features are enabled.

## Important APIs/Data Structures
- Exposes `Curl_HMAC_SHA256`, a `struct HMAC_params` descriptor consumed by libcurl's HMAC layer.
- Declares the one-shot helper `Curl_sha256it(unsigned char *output, const unsigned char *input, size_t len)`.
- Defines `CURL_SHA256_DIGEST_LENGTH` as the fixed digest size unless a backend already provided it.

## Control Flow
- Entire header is gated by feature macros: it is compiled only when at least one of AWS auth, digest auth, libssh2, or SSL support is enabled.
- No runtime logic exists here; runtime behavior is delegated to the implementation selected elsewhere.

## Dependencies
- Includes `curl_setup.h` for common types/macros and `curl_hmac.h` for the HMAC descriptor contract.

## Integration Points
- Acts as the contract between backend-specific SHA-256 implementations and auth/signing code that wants a uniform HMAC/hash interface.
- The exported `Curl_HMAC_SHA256` is designed to plug into generic HMAC code rather than direct call sites knowing backend details.

## Risks
- Because this is only a declaration header, mismatches between declared digest length and backend implementation would surface later in hashing/HMAC consumers.
- Feature gating means some builds will not provide this API at all; call sites must honor the same preprocessor conditions.

## Test/Build Signals
- Build signal is primarily conditional compilation coverage across auth and TLS feature sets.
- No local tests are referenced here; validation depends on downstream auth/signature tests using SHA-256.

