## `sources/bpf-next/crypto/testmgr.h`

This header is a data-heavy part of the kernel crypto self-test framework. In the visible chunk it defines the core test-vector record types, a few helper macros/constants, and a very large catalog of static `*_tv_template[]` fixtures for asymmetric crypto, KPP/DH/ECDH, and many hash/HMAC algorithms. It is not algorithm implementation code; its role is to provide canonical inputs, expected outputs, and expected error paths for whatever test runner consumes these tables.

Important symbols and configuration visible here:
- `MAX_IVLEN` sets a shared IV-size cap (`32`) for symmetric/AEAD test infrastructure.
- `struct hash_testvec`, `cipher_testvec`, `aead_testvec`, `drbg_testvec`, `akcipher_testvec`, `sig_testvec`, and `kpp_testvec` define the per-algorithm test contract. Common fields encode raw buffers, sizes, expected errors, FIPS skip flags, public/private-key expectations, and whether key generation is part of the test (`genkey`).
- `sig_testvec.algo` uses `enum OID`, and ECC-related signature sizes use `ECC_MAX_BYTES`, tying this header to OID and ECC internals.
- `be64_to_cpua(...)` is an endian-normalization macro for embedding big-endian 64-bit words into byte arrays while still matching CPU layout; many ECDSA signature fixtures use it.
- Build/configuration branches materially change the compiled test corpus:
  - `#ifndef CONFIG_CRYPTO_FIPS` excludes some RSA vectors in FIPS builds.
  - `#ifdef CONFIG_CPU_BIG_ENDIAN` changes signature literal layout.
  - `#ifdef __LITTLE_ENDIAN` / `#else` alter serialized KPP secret headers for DH/ECDH parameter blobs.
  - `__maybe_unused` marks some FFDHE template arrays as conditionally consumed.

Dependencies and integration role visible from the chunk:
- Includes `linux/oid_registry.h` for OID constants and `crypto/internal/ecc.h` for ECC size definitions.
- The data is organized exactly for a separate test harness to iterate over by algorithm family: RSA/PKCS#1, ECDSA in raw/X9.62/P1363 encodings, EC-RDSA/GOST, classic DH, FFDHE groups, ECDH on P-192/P-256/P-384, then hash/HMAC suites such as MD4, MD5, RIPEMD-160, SHA-1/2/3, Streebog, and SM3.
- KPP fixtures encode provider-facing “secret” blobs, not just mathematical secrets. That suggests the consumer expects ABI-stable serialized parameter formats, so these tables also act as interface regression tests.

Risks and sharp edges in the visible code:
- The file is highly error-prone to edit: a single byte, size field, or conditional-endian encoding mistake would silently invalidate vectors.
- FIPS gating means coverage differs by build; debugging failures requires checking whether a vector is compiled in or deliberately skipped.
- The KPP `secret` buffers are serialized metadata plus payload, so the declared `*_size` fields and the embedded length fields must stay in sync.
- ECDSA fixtures appear in multiple encodings (raw limb layout, X9.62 DER, P1363), so consumers must select the matching table/decoder.
- Several structs allow expected errors (`setkey_error`, `crypt_error`, `digest_error`); tests are not all “success path” vectors, so callers must distinguish negative tests from implementation bugs.

Study notes:
- Treat this file as the source of truth for crypto self-test fixtures and ABI-format expectations, not for crypto logic.
- Start by mapping each `*_tv_template[]` array to the corresponding struct type and encoding style.
- Pay special attention to how endianness macros and `CONFIG_CRYPTO_FIPS` alter compiled data; many apparent byte-order oddities are intentional.
- This chunk is partial: it ends mid-way through the SHA-384 section, so any inventory of all vectors in `testmgr.h` would be incomplete from the provided view alone.
