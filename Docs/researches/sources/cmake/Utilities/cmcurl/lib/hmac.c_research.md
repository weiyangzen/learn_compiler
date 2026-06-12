# Research: sources/cmake/Utilities/cmcurl/lib/hmac.c

## Purpose
`hmac.c` provides a generic RFC 2104 HMAC implementation parameterized by a hash backend. It is shared infrastructure for authentication and signing features such as NTLM core, AWS SigV4, digest-related code paths, or SSL-adjacent users enabled by compile-time options.

## Important APIs/data structures
- `struct HMAC_context` and `struct HMAC_params` are consumed from `curl_hmac.h`.
- `Curl_HMAC_init(...)`: allocates an HMAC context, normalizes the key, and primes inner/outer hash contexts.
- `Curl_HMAC_update(...)`: feeds request data into the inner hash.
- `Curl_HMAC_final(...)`: finalizes the inner hash, feeds it into the outer hash, writes the digest, and frees the context.
- `Curl_hmacit(...)`: convenience helper that performs init, chunked update, and final in one call.

## Control flow
`Curl_HMAC_init()` computes one contiguous allocation holding the wrapper context, two hash contexts, and temporary digest storage. If the caller-supplied key exceeds `maxkeylen`, the code hashes the key first and uses the digest as the effective key, matching HMAC rules. It then initializes both hash contexts and feeds XORed key bytes with `ipad` and `opad`, padding the remainder of the block with constant pad bytes.

Streaming updates are intentionally trivial: `Curl_HMAC_update()` just forwards data into the inner context's `hupdate`. Finalization is two-stage: finalize inner, append inner digest to the outer context, finalize outer, and free the context.

`Curl_hmacit()` is the practical API for one-shot callers. It guards `size_t` to `unsigned int` conversion on the key length, then updates in `UINT_MAX`-bounded chunks so very large buffers can still be hashed through an interface whose backend update routine takes an unsigned int length.

## Dependencies
- `curl_hmac.h` for the hash backend vtable and context layout.
- `curl_setup.h` and curl allocation helpers (`curlx_malloc`, `curlx_free`).
- Compile-time feature flags determine whether the file is built at all.

## Integration points
- Used by authentication/signing subsystems that need keyed hashes without duplicating backend-specific glue.
- The design deliberately decouples HMAC from any single digest algorithm; callers provide MD5/SHA-family implementations through `HMAC_params`.

## Risks
- `Curl_HMAC_final()` frees the context unconditionally, so callers must treat the context as single-use after finalization.
- Backend callbacks are assumed to succeed except for `hinit`; failures in `hupdate`/`hfinal` are not surfaced here.
- The one-shot API guards the key length conversion but relies on repeated chunking for data lengths larger than `UINT_MAX`.

## Test/build signals
- File is compiled only when one of several features needs it: NTLM core without SSPI, AWS auth, digest auth, or SSL-related builds.
- The chunking logic in `Curl_hmacit()` and long-key reduction path are natural unit-test targets because they exercise the nontrivial branches.
