# Chunk Research: chunk_e9c41c0b6fda_0001

Source path: `sources/linux/crypto/testmgr.h`
Line range: 1-5625

## Scope And Purpose

This chunk is the opening portion of Linux's crypto test-manager vector header. It defines the shared test-vector data contracts used by `crypto/testmgr.c`, then supplies static vectors for asymmetric crypto, key-agreement protocols, and the first hash/digest algorithms. There is no runtime function implementation here; the "control flow" is data-driven through arrays of typed records and through preprocessor branches that change which bytes are compiled.

The chunk begins the include guard `_CRYPTO_TESTMGR_H`, includes `linux/oid_registry.h` and `crypto/internal/ecc.h`, defines `MAX_IVLEN`, and declares the common vector structs:

- `struct hash_testvec`: hash/HMAC message, optional key, expected digest, sizes, expected setkey/digest errors, and FIPS skip flag.
- `struct cipher_testvec`: symmetric cipher key, IVs, plaintext/ciphertext, weak-key flag, sizes, FIPS skip, and expected errors.
- `struct aead_testvec`: AEAD key, IV, plaintext, associated data, authenticated ciphertext, auth failure flag, weak-key flag, sizes, and expected errors.
- `struct drbg_testvec`: entropy, prediction-resistance entropy, additional data, personalization string, and expected DRBG output.
- `struct akcipher_testvec`: asymmetric cipher key/message/ciphertext sizes and public-key-vector flag.
- `struct sig_testvec`: signature key, optional parameters, message, signature, sizes, public-key-vector flag, and `enum OID` algorithm id.
- `struct kpp_testvec`: key-agreement secrets, peer public key, expected generated public key, expected shared secret, sizes, and `genkey` flag.

## APIs And Data Exports

The visible exports in this chunk are header-local `static const` templates, intended to be included by the crypto test manager rather than linked as external symbols. The primary arrays covered are:

- `rsa_tv_template`: RSA akcipher vectors with DER-encoded private/public keys, messages, ciphertexts, explicit byte sizes, and one public-key-only verification/decrypt vector.
- `ecdsa_nist_p192_tv_template`, `ecdsa_nist_p256_tv_template`, `ecdsa_nist_p384_tv_template`, `ecdsa_nist_p521_tv_template`: raw ECDSA public-key signature vectors for NIST curves using SHA-family message digests.
- `x962_ecdsa_nist_p192_tv_template`, `x962_ecdsa_nist_p256_tv_template`, `x962_ecdsa_nist_p384_tv_template`, `x962_ecdsa_nist_p521_tv_template`: the same conceptual ECDSA tests with X9.62/DER encoded signatures.
- `p1363_ecdsa_nist_p256_tv_template`: one P1363 fixed-width ECDSA signature vector.
- `ecrdsa_tv_template`: EC-RDSA vectors with GOST parameter encodings and OID selectors.
- `pkcs1_rsa_none_tv_template` and `pkcs1_rsa_tv_template`: RSA signature vectors for PKCS#1, including the "none" hash variant and a CAVS SHA-256 case.
- `dh_tv_template`: finite-field DH vectors carrying explicit p/g/key parameters inside encoded secrets.
- `ffdhe2048_dh_tv_template`, `ffdhe3072_dh_tv_template`, `ffdhe4096_dh_tv_template`, `ffdhe6144_dh_tv_template`, `ffdhe8192_dh_tv_template`: RFC-style fixed-group DH vectors, marked `__maybe_unused`.
- `ecdh_p192_tv_template`, `ecdh_p256_tv_template`, `ecdh_p384_tv_template`: ECDH vectors for NIST curves.
- Hash vectors starting at `md4_tv_template` and continuing through `sha384_tv_template` in this chunk: MD4, SHA3-224/256/384/512, MD5, RIPEMD-160, Streebog-256/512, HMAC-Streebog-256/512, SM3, HMAC-SM3, SHA-1, SHA-224, SHA-256, and the beginning of SHA-384.

The helper macro `be64_to_cpua()` is defined differently under `CONFIG_CPU_BIG_ENDIAN` and little-endian builds. It is used by the raw ECDSA vectors to initialize compound-literal byte arrays in the word order expected by the ECC implementation. The vector sizes use `ECC_MAX_BYTES` from `crypto/internal/ecc.h`, and the EC-RDSA vectors use OID values from `linux/oid_registry.h`.

## Control Flow

There is no executable branch logic beyond preprocessing. Test execution is delegated to downstream consumers that iterate the arrays and interpret each struct field.

Visible compile-time branches are significant:

- `#ifndef CONFIG_CRYPTO_FIPS` excludes selected RSA akcipher vectors from FIPS builds. The excluded cases include shorter RSA key sizes or cases that are not suitable for FIPS-mode execution.
- `#ifdef CONFIG_CPU_BIG_ENDIAN` changes byte order emitted by `be64_to_cpua()` so raw ECDSA signatures are laid out correctly for the target architecture.
- Many KPP secret blobs use `#ifdef __LITTLE_ENDIAN` to encode internal length/type fields in native endian form for DH and ECDH parser inputs.
- FFDHE vectors are annotated `__maybe_unused`, indicating their inclusion depends on build/test selection and avoiding compiler warnings when unused.
- `public_key_vec = true` marks signature and RSA vectors that should be exercised with public-key semantics. `genkey = true` marks key-agreement vectors where the tested implementation should generate the local private/public material rather than consuming a fully specified local secret.

The data flow for a downstream test is straightforward: select the algorithm's template, set keys/parameters from the vector, run the relevant crypto operation, then compare output/error status to the vector's expected values and size fields.

## State And Invariants

The only state is immutable compile-time data. Key invariants visible in this chunk:

- Size fields must match the adjacent byte strings exactly; the test manager relies on explicit sizes because many vectors contain NUL bytes.
- Empty plaintext test cases generally omit `psize` or set it to zero; nonempty strings must supply exact byte lengths.
- Signature vectors distinguish raw fixed-width signatures from X9.62 DER signatures and P1363 signatures by array name and `c_size`; consumers must not infer the encoding solely from `struct sig_testvec`.
- KPP `secret_size`, `b_secret_size`, `b_public_size`, `expected_a_public_size`, and `expected_ss_size` define binary contracts for parsers and comparison buffers.
- `genkey` KPP cases commonly provide a minimal local `secret` header and a full `b_secret`/`b_public`, so the expected public key/shared secret may be produced through generated local state.
- `zeroed_string[48]` is declared but not used in this chunk; it is likely referenced by later vectors in this file.

## Dependencies

This chunk depends on kernel crypto test-manager conventions and several external definitions:

- `bool`, fixed integer aliases, and kernel error-code conventions are expected from the including kernel environment.
- `enum OID` and GOST OID constants such as `OID_gost2012PKey256` and `OID_gost2012PKey512` come from `linux/oid_registry.h`.
- `ECC_MAX_BYTES` comes from `crypto/internal/ecc.h` and controls the raw ECDSA signature buffer size.
- `CONFIG_CRYPTO_FIPS`, `CONFIG_CPU_BIG_ENDIAN`, and `__LITTLE_ENDIAN` are build configuration or compiler-endian macros.
- `__maybe_unused` is a kernel annotation used on large FFDHE tables.

The comments identify provenance for some vectors: RSA encryption vectors are borrowed from OpenSSL; PKCS#1 RSA-none vectors cite external .NET/RSA examples; PKCS#1 RSA signature vectors cite CAVS; MD4 and SHA-family sections cite RFC/FIPS/NIST sources.

## Risks And Edge Cases

- The file is extremely data dense; a one-byte or one-size typo silently changes a test oracle. Manual edits to byte strings are high risk.
- Endian-dependent KPP secret headers and `be64_to_cpua()` make behavior architecture-sensitive. Any consumer assuming network byte order for all fields would misread these vectors.
- FIPS gating means vector coverage differs by build. A failure to preserve `CONFIG_CRYPTO_FIPS` guards can add non-FIPS-approved vectors to FIPS runs or remove intended non-FIPS coverage.
- Raw ECDSA signatures are padded to `ECC_MAX_BYTES * 2`; this couples vector layout to kernel ECC maximum sizing rather than only the curve size.
- Some public-key-only vectors intentionally omit private key material. Consumers must honor `public_key_vec` instead of assuming every key blob is private.
- The large FFDHE8192 vectors create significant object size and compile-time cost; the `__maybe_unused` annotation reduces warning noise but not storage if included.
- The chunk terminates mid-array inside `sha384_tv_template`; any per-file synthesis must merge with the next chunk before claiming complete SHA-384 coverage.

## Unresolved Cross-Chunk References

- The include guard closes only at the end of `testmgr.h`, outside this chunk.
- `sha384_tv_template` starts at line 5551 but is incomplete at line 5625; its long 1023-byte plaintext vector, digest, closing braces, and later SHA-512/hash/HMAC/cipher/AEAD/DRBG/compression templates continue in later chunks.
- `zeroed_string[48]` is declared in this chunk but not consumed here.
- The actual mapping from algorithm names to these template arrays is not in this header chunk; it is expected in `crypto/testmgr.c` or later portions of the test-manager codebase.
- The struct fields for cipher, AEAD, and DRBG are defined here, but most corresponding vector arrays occur after this chunk.
