## `sources/bpf-next/crypto/testmgr.h` (chunk `chunk-4da4836c10a3-00003-of-00006`)

This chunk is a large, data-only portion of the crypto test corpus. It defines `static const` arrays of `aead_testvec`, `hash_testvec`, and `cipher_testvec` instances for symmetric ciphers, MACs, AEAD constructions, and block-mode variants. The visible role is to provide known-answer tests and edge-case vectors for a test harness elsewhere in `testmgr.h`/the crypto self-test path.

Important symbols and patterns:
- `sm4_ccm_tv_template`: AEAD vectors for SM4-CCM, including RFC 8998 material and generated cases with varying `assoc`/`alen`, empty plaintext, and a very large 719-byte plaintext case.
- `sm4_cbcmac_tv_template`, `sm4_cmac128_tv_template`, `sm4_xcbc128_tv_template`: SM4 MAC validation sets using `hash_testvec`.
- `cast6_*_tv_template`: CAST6 vectors for raw block mode plus `cbc`, `ctr`, `lrw`, and `xts`; visible fields include `iv`, `iv_out`, and long generated plaintext/ciphertext streams.
- `aes_tv_template`, `aes_cbc_tv_template`, `aes_ctr_tv_template`, `aes_ctr_rfc3686_tv_template`, `aes_lrw_tv_template`, `aes_xts_tv_template`: AES known-answer vectors from FIPS, NIST SP800-38A, RFC 3686, RFC 3602, IEEE P1619/XTS, plus generated long-stream cases.
- Many `hmac_<hash>_<cipher>_*_tv_temp` arrays: authenticated-encryption style test vectors combining HMAC with AES-CBC, AES-CTR RFC3686, DES-CBC, DES3-EDE-CBC, and `ecb_cipher_null`.
- Endianness-dependent key preambles under `#ifdef __LITTLE_ENDIAN`: these encode metadata bytes such as “rta length”, “rta type”, and encryption key length inside the key blob for authenc-style algorithms.
- Shared field conventions: `klen`, `plen`, `clen`, `alen`, `iv_out`, `fips_skip`, and helpers like `zeroed_string`.

Dependencies and integration role:
- Depends on struct layouts defined earlier in the file: `cipher_testvec`, `hash_testvec`, `aead_testvec`.
- Depends on compile-time endianness via `__LITTLE_ENDIAN`.
- Depends on shared constants/helpers such as `zeroed_string`.
- The arrays are designed for a table-driven crypto validation path: the harness can select a template by algorithm/mode and compare encrypt/decrypt/MAC outputs exactly, including IV post-state (`iv_out`) and auth tag layout.

Risks and noteworthy details:
- The authenc-style `key` blobs are not plain keys; they embed algorithm metadata and are endian-sensitive. Misreading them as raw key bytes would break tests.
- `clen` often includes ciphertext plus tag length, while `plen` excludes tag/AAD. Consumers must handle AEAD lengths carefully.
- `iv_out` is meaningful for stateful modes like CBC/CTR and should be validated, not ignored.
- Some vectors deliberately exercise boundary behavior: zero-length plaintext, empty AAD, long payloads, wrap-around counters, and sector/tweak-based disk modes (`LRW`, `XTS`).
- `fips_skip = 1` on at least one XTS case indicates conditional exclusion in FIPS contexts.
- Several vectors are sourced from standards (`FIPS-197`, `RFC 3602`, `RFC 3686`, `SP800-38A`, RFC 8998) while others are “Generated with Crypto++” or “Generated from TF test vectors”; provenance matters when tracing mismatches.

Study notes:
- This chunk is best read as a catalog of algorithm coverage rather than executable logic.
- The visible progression shows how the test manager validates both primitive correctness and mode-specific state handling across legacy ciphers (DES/3DES, CAST6), SM4, and AES.
- For authenc vectors, note the recurring layout: metadata-prefixed `key`, `assoc` carrying IV or packet header bytes, then `ctext` storing ciphertext concatenated with HMAC/tag bytes.
- For storage modes (`LRW`, `XTS`), the `iv` acts as sector/tweak input rather than a conventional nonce.
