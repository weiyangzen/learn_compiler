# Chunk Research: chunk_0cba5e8404a3_0002

Source path: `sources/linux/crypto/testmgr.h`
Line range: 5626-12675

## Scope

This chunk is a data-only region of the Linux crypto test manager header. It contains static test-vector arrays used by `crypto/testmgr.c` self-test routines. The chunk begins in the middle of the final SHA-384 vector's long plaintext literal, closes `sha384_tv_template`, defines many complete hash and cipher vector arrays, then ends in the middle of `sm4_gcm_tv_template`.

The visible exported API surface is a set of `static const` arrays whose names are later referenced from `alg_test_descs` through `__VECS(...)` or `____VECS(...)` initializers. There are no functions, macros, loops, or local executable control-flow constructs in this chunk.

## APIs And Data Contracts

The chunk uses three test-vector structures defined earlier in the file:

- `struct hash_testvec`: fields visible here include `key`, `ksize`, `plaintext`, `psize`, `digest`, and `fips_skip`.
- `struct cipher_testvec`: fields visible here include `key`, `klen`, `iv`, `iv_out`, `ptext`, `ctext`, `len`, `wk`, and `setkey_error`.
- `struct aead_testvec`: fields visible here include `key`, `klen`, `iv`, `ptext`, `plen`, `assoc`, `alen`, `ctext`, and `clen`.

Hash-vector arrays in this chunk:

- `sha512_tv_template` for SHA-512 NIST/kerneli vectors.
- `wp512_tv_template`, `wp384_tv_template`, and `wp256_tv_template` for Whirlpool-family output lengths.
- HMAC vectors: `hmac_md5_tv_template`, `hmac_rmd160_tv_template`, `hmac_sha1_tv_template`, `hmac_sha224_tv_template`, `hmac_sha256_tv_template`, `hmac_sha384_tv_template`, `hmac_sha512_tv_template`, `hmac_sha3_224_tv_template`, `hmac_sha3_256_tv_template`, `hmac_sha3_384_tv_template`, and `hmac_sha3_512_tv_template`.
- MAC vectors: `aes_cmac128_tv_template`, `aes_cbcmac_tv_template`, `des3_ede_cmac64_tv_template`, and `aes_xcbc128_tv_template`.

Cipher-vector arrays in this chunk:

- DES family: `des_tv_template`, `des_cbc_tv_template`, `des_ctr_tv_template`, `des3_ede_tv_template`, `des3_ede_cbc_tv_template`, and `des3_ede_ctr_tv_template`.
- Blowfish family: `bf_tv_template`, `bf_cbc_tv_template`, and `bf_ctr_tv_template`.
- Twofish family: `tf_tv_template`, `tf_cbc_tv_template`, `tf_ctr_tv_template`, `tf_lrw_tv_template`, and `tf_xts_tv_template`.
- Serpent family: `serpent_tv_template`, `serpent_cbc_tv_template`, `serpent_ctr_tv_template`, `serpent_lrw_tv_template`, and `serpent_xts_tv_template`.
- SM4 family: `sm4_tv_template`, `sm4_cbc_tv_template`, `sm4_ctr_tv_template`, `sm4_ctr_rfc3686_tv_template`, `sm4_cts_tv_template`, and `sm4_xts_tv_template`.

AEAD-vector content begins with `sm4_gcm_tv_template`. The chunk includes the RFC 8998 Appendix A.1 SM4-GCM case, two zero-key cases derived from AES-GCM vectors using `zeroed_string`, and several explicit key/IV/plaintext/AAD/ciphertext/tag cases. The array continues beyond this chunk.

## Control Flow

The only control flow involving this chunk occurs in `testmgr.c`, outside the header. `alg_test()` locates an `alg_test_descs` entry by algorithm name, then dispatches to hash, skcipher, cipher, or AEAD test helpers. Descriptor entries bind many arrays from this chunk to algorithms, for example `sha512`, `wp512`, `xcbc(aes)`, `hmac(sha256)`, `hmac(sha3-512)`, `ecb(des)`, `ctr(des3_ede)`, `xts(twofish)`, `xts(serpent)`, `xts(sm4)`, and `gcm(sm4)`.

For hash arrays, `alg_test_hash()` and `__alg_test_hash()` iterate over `struct hash_testvec` entries, skip entries marked `fips_skip` when FIPS mode is enabled, and run both ahash and shash paths where available. The HMAC and MAC arrays depend on the harness setting keys before digesting keyed vectors.

For `struct cipher_testvec` arrays, `test_cipher()` and `test_skcipher_vec_cfg()` set the key, optionally set `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS` when `wk` is true, encrypt or decrypt using `ptext`/`ctext`, compare the full `len`, and validate `iv_out` for modes that mutate IV/counter state. Vectors with `setkey_error = -EINVAL` are expected to fail key setup rather than run encryption.

For `sm4_gcm_tv_template`, `test_aead_vec_cfg()` computes `authsize` as `clen - plen`, sets the key, calls `crypto_aead_setauthsize()`, builds scatterlists from AAD plus plaintext or ciphertext, and verifies encryption/decryption. A missing `iv` is interpreted by the harness as an all-zero IV.

## State And Dependencies

The arrays are immutable `static const` file-scope data. Runtime state lives in the test harness: allocated transforms, requests, scatterlists, IV scratch buffers, request flags, and FIPS mode. This chunk contributes expected bytes and metadata only.

Important dependencies visible or implied in this chunk:

- Earlier declarations of `struct hash_testvec`, `struct cipher_testvec`, `struct aead_testvec`, `MAX_IVLEN`, and `zeroed_string`.
- Linux error code `-EINVAL` used by weak DES-key vectors.
- `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS`, triggered through the `wk` field in DES weak-key cases.
- Algorithm descriptor mappings in `sources/linux/crypto/testmgr.c`; unused arrays would compile but would not be exercised unless a descriptor references them.
- Generic-driver comparison paths in `testmgr.c` for several algorithms, such as SHA-512, SHA-3 HMAC variants, CMAC/XCBC, and XTS modes.

## Risks

- Boundary risk: the chunk starts inside a string literal for `sha384_tv_template` and ends inside `sm4_gcm_tv_template`; a merged per-file report must combine adjacent chunks to understand those full arrays.
- Length-field correctness is critical. `psize`, `ksize`, `len`, `plen`, `alen`, and `clen` must match the byte-string literals or harness comparison and scatterlist setup can fail or read the wrong expected span.
- AEAD `clen - plen` is treated as authentication tag length. Incorrect values in SM4-GCM vectors would test the wrong tag size.
- `iv_out` values for CBC/CTR vectors are behavioral assertions about IV mutation. They are easy to break when altering vector lengths or mode semantics.
- Weak-key DES vectors intentionally expect `setkey_error = -EINVAL`; removing `wk` or changing expected errors would turn negative tests into false failures.
- `fips_skip` appears on selected HMAC vectors with non-approved or special-case inputs. Its meaning depends on global `fips_enabled` logic in `testmgr.c`.
- Several vectors use `zeroed_string`, which is a fixed-size zero buffer declared earlier. Any vector referencing it must keep requested lengths within that buffer's capacity.

## Unresolved Cross-Chunk References

- Lines before 5626 contain the start of the SHA-384 test vector whose plaintext, `psize`, and digest are closed at 5626-5736.
- Lines after 12675 contain the remainder of `sm4_gcm_tv_template`, including more SM4-GCM cases and the array terminator.
- The descriptor table in `sources/linux/crypto/testmgr.c` determines which arrays in this chunk are live for particular algorithm names.
- Later chunks of `testmgr.h` provide additional SM4 AEAD/MAC arrays and many other algorithm vectors that share the same struct contracts and harness paths.
