# Chunk Research: chunk_bd01581dc610_0003

Source: `sources/linux/crypto/testmgr.h`
Line range: 12676-19878

## Scope

This chunk is a data-only region of Linux crypto self-test vectors. It starts in the tail of `sm4_gcm_tv_template[]`, then defines complete SM4 CCM/hash-MAC vectors, CAST6 block/mode vectors, many AES and authenc AEAD vectors, AES LRW/XTS/CTR vectors, and ends inside `aes_ctr_rfc3686_tv_template[]`.

No executable functions, macros, or dispatch tables are defined in this chunk. Its API surface is the set of `static const` arrays consumed elsewhere in `testmgr.h`/`testmgr.c` through `struct aead_testvec`, `struct hash_testvec`, and `struct cipher_testvec`.

## APIs and Data Exports

- `sm4_ccm_tv_template[]` at 12867-13176: `struct aead_testvec` entries for SM4-CCM, including RFC 8998 Appendix A.2 and generated AES-CCM-derived cases. Uses `.key`, `.klen`, `.iv`, `.ptext`, `.assoc`, `.alen`, `.ctext`, `.plen`, and `.clen`.
- `sm4_cbcmac_tv_template[]`, `sm4_cmac128_tv_template[]`, and `sm4_xcbc128_tv_template[]` at 13177-13319: `struct hash_testvec` keyed MAC vectors using `.key`, `.plaintext`, `.digest`, `.psize`, and `.ksize`.
- `cast6_tv_template[]`, `cast6_cbc_tv_template[]`, `cast6_ctr_tv_template[]`, `cast6_lrw_tv_template[]`, and `cast6_xts_tv_template[]` at 13320-14069: `struct cipher_testvec` entries for CAST6 raw block, CBC, CTR, LRW, and XTS modes. Several cases use `.iv_out` to validate final IV/counter state.
- `aes_tv_template[]`, `aes_cbc_tv_template[]`, `aes_lrw_tv_template[]`, `aes_xts_tv_template[]`, `aes_ctr_tv_template[]`, and the first part of `aes_ctr_rfc3686_tv_template[]` at 14070-19878: AES cipher vectors covering ECB-like single-block AES, CBC, LRW, XTS, CTR, and RFC3686 CTR with nonce appended to key material.
- Authenc AEAD vectors at 14456-18489: `hmac_{md5,sha1,sha224,sha256,sha384,sha512}_aes_cbc_tv_temp[]`, matching AES-CTR-RFC3686 variants for MD5/SHA1/SHA224/SHA256/SHA384/SHA512, null-cipher templates, DES-CBC templates, and DES3-EDE-CBC templates. These are `struct aead_testvec` definitions for authenc-style combined authentication/encryption algorithms.

Approximate complete arrays defined in this chunk are: one SM4-CCM AEAD array, three SM4 keyed hash/MAC arrays, five CAST6 cipher arrays, five AES cipher arrays before LRW/XTS/CTR, twenty-six authenc AEAD arrays, AES-LRW, AES-XTS, AES-CTR, and the beginning of AES-CTR-RFC3686. The exact test count is fixed by C initializers rather than separate count constants in this chunk.

## Control Flow

There is no local branching or runtime control flow. Control flow is implicit:

1. The crypto test manager chooses an algorithm entry from mapping tables outside this chunk.
2. That entry points at one of these static arrays and a test count.
3. Generic cipher, hash, or AEAD test routines allocate a transform, call setkey/setauthsize as needed, run encrypt/decrypt or digest operations, and compare output against `.ctext`, `.ptext`, `.digest`, `.iv_out`, and length fields.
4. For authenc vectors, the key bytes encode `struct rtattr`-style authentication and encryption key attributes. Comments mark fields such as RTA length, type, and encryption key length; consumers rely on authenc setkey parsing outside this chunk.

The main behavior encoded by this chunk is therefore declarative: lengths, expected output bytes, final IV/counter bytes, skipped-in-FIPS flags, and source-vector provenance comments determine how external test loops behave.

## State and Invariants

- All arrays are `static const`; they are immutable file-local state.
- Length fields are authoritative. For AEAD vectors, `.plen`, `.alen`, and `.clen` must match the string literal byte counts, with `.ctext` representing ciphertext concatenated with authentication tag. Authenc `.clen` values commonly use expressions such as `64 + 32` to encode plaintext length plus digest/tag length.
- For keyed hashes, `.psize` and `.ksize` define how much of `.plaintext` and `.key` is consumed.
- For cipher vectors, `.len` defines both plaintext and ciphertext size. `.iv_out` is present where the external cipher test harness checks post-operation IV or counter state.
- `zeroed_string` is referenced by earlier/later vectors visible at the boundary and is defined elsewhere in the file.
- `aes_xts_tv_template[]` has one `.fips_skip = 1` vector at line 18761 for the all-zero XTS-AES key case, so FIPS mode should skip that known-disallowed test.
- No `.novrfy`, `.wk`, `.setkey_error`, `.setauthsize_error`, `.crypt_error`, or hash error expectations are present in the requested range. The visible vectors are success-path tests except for the FIPS skip marker.

## Dependencies

- Type definitions for `struct aead_testvec`, `struct hash_testvec`, and `struct cipher_testvec` appear earlier in `testmgr.h`.
- The arrays depend on Linux crypto implementations and mode templates for SM4, CAST6, AES, HMAC, CMAC, CBC-MAC, XCBC, CCM, CBC, CTR, LRW, XTS, RFC3686 CTR, DES, DES3-EDE, `ecb(cipher_null)`, and authenc composition.
- External mapping tables outside this chunk must reference the correct array symbol and vector count. Renaming or moving an array without updating those tables would silently break algorithm coverage or build references.
- Authenc vectors depend on the kernel authenc key format; the embedded RTA-style key encoding is not self-describing to the C type system and must remain byte-accurate.
- Several vectors are imported from RFCs, NIST SP800-38A, IEEE P1619 documents, Crypto++, and generated transformations. The comments are provenance only; the test harness does not validate provenance.

## Notable Data Groups

- SM4 coverage includes the tail of SM4-GCM from the previous chunk, complete SM4-CCM vectors, and SM4 CBC-MAC/CMAC/XCBC keyed hash vectors.
- CAST6 coverage includes RFC 2612 block vectors and generated mode vectors for CBC, CTR, LRW, and XTS with long 512-byte examples.
- AES basic coverage includes FIPS-197 single-block keys of 128/192/256 bits and Crypto++ generated long-block vectors.
- AES-CBC coverage includes RFC 3602, NIST SP800-38A AES-192/AES-256, generated Crypto++ cases, and `.iv_out` verification.
- Authenc coverage repeats a structured matrix: HMAC digest family times AES-CBC or AES-CTR-RFC3686, plus null cipher, DES-CBC, and DES3-EDE-CBC variants. These validate authentication tag lengths of MD5/SHA1/SHA224/SHA256/SHA384/SHA512 and encryption key sizes of AES-128/192/256, DES, and 3DES.
- AES storage-mode coverage includes LRW vectors from IEEE P1619 discussions and XTS-AES vectors, including long 512-byte data units and a FIPS-skipped all-zero key case.
- CTR coverage includes NIST SP800-38A Appendix F.5, Crypto++ counter wrap/final-counter cases, and RFC3686 key+nonce layouts. The requested chunk ends before the final RFC3686 array initializer closes.

## Risks

- Boundary risk: line 12676 is in the middle of `sm4_gcm_tv_template[]`; the opening symbol, earlier SM4-GCM vectors, and maybe count references are in the previous chunk. A merger must not treat the initial bytes as a standalone declaration.
- Boundary risk: line 19878 is in the middle of a large generated `aes_ctr_rfc3686_tv_template[]` entry. The remaining plaintext/ciphertext bytes, `.len`, closing braces, and following arrays are in the next chunk.
- Literal length drift is the highest maintenance risk. C string literals with embedded NUL bytes do not protect against a mismatched `.plen`, `.clen`, `.len`, `.psize`, or `.ksize`; mistakes surface only as runtime self-test failures.
- Authenc key encoding is fragile because RTA length/type and encryption-key length comments must match the byte stream. A byte-order or length mistake can make setkey fail before cryptographic comparison.
- `.iv_out` expectations encode mode-specific state transitions. Different implementations must match the test manager's expected counter/IV update semantics, not only the ciphertext.
- Some vectors use very long string literals. Merge conflicts or line edits can easily remove, duplicate, or reorder bytes without compiler diagnostics.
- The FIPS skip flag on the all-zero XTS vector is semantically important; losing it would create false failures or policy violations under FIPS-mode test runs.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `sm4_gcm_tv_template[]` and the context for the partial SM4-GCM vector that continues through lines 12676-12865.
- Previous chunk or file header: owns definitions of `zeroed_string` and the test vector struct declarations referenced here.
- Later chunk: owns the rest and closure of `aes_ctr_rfc3686_tv_template[]`, including the remaining generated Crypto++ vector body after line 19878.
- Later or earlier table chunks: own algorithm-to-template mappings and vector counts that reference these symbols. This chunk alone does not show which exact `alg_test_desc` entries consume each array.
- Test execution logic in `testmgr.c` or other portions of `testmgr.h` determines how `.fips_skip`, `.iv_out`, authenc keys, and AEAD tag lengths are interpreted.
