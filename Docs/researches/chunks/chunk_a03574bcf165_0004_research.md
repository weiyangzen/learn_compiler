# Chunk Research: chunk_a03574bcf165_0004

Source path: `sources/linux/crypto/testmgr.h`  
Line range: 19879-27109

## Scope

This chunk is a data-only section of the Linux crypto test manager header. It contains static test-vector arrays consumed by `crypto/testmgr.c` and related algorithm lookup tables elsewhere in `testmgr.h`. There are no executable functions or local control structures in this range; behavior is driven by how the generic test manager iterates these `static const` arrays and interprets their struct fields.

The chunk starts in the middle of `aes_ctr_rfc3686_tv_template[]` and ends in the middle of `aria_cbc_tv_template[]`, so both endpoints depend on adjacent chunks for complete array definitions.

## APIs And Data Structures

Visible arrays use four shared test-vector APIs:

- `struct aead_testvec`: AEAD inputs and expected outputs through `.key`, `.klen`, `.iv`, `.assoc`, `.alen`, `.ptext`, `.plen`, `.ctext`, `.clen`, and negative-authentication flag `.novrfy`.
- `struct drbg_testvec`: deterministic random bit generator inputs through `.entropy`, prediction-resistance entropy `.entpra`/`.entprb`, expected output `.expected`, additional input `.addtla`/`.addtlb`, personalization `.pers`, and corresponding length fields.
- `struct cipher_testvec`: block/stream cipher vectors through `.key`, `.klen`, `.iv`, `.iv_out`, `.ptext`, `.ctext`, and `.len`.
- `struct hash_testvec`: keyed MAC/hash vectors through `.key`, `.plaintext`, `.digest`, `.psize`, and `.ksize`.

The named templates fully or partially visible in this range are:

- Tail of `aes_ctr_rfc3686_tv_template[]` from the previous chunk.
- `aes_gcm_tv_template[]`.
- `aes_gcm_rfc4106_tv_template[]`.
- `aes_gcm_rfc4543_tv_template[]`.
- `aes_ccm_tv_template[]`.
- `aes_ccm_rfc4309_tv_template[]`.
- `rfc7539_tv_template[]`.
- `rfc7539esp_tv_template[]`.
- `aegis128_tv_template[]`.
- `drbg_pr_sha256_tv_template[]`.
- `drbg_pr_hmac_sha256_tv_template[]`.
- `drbg_pr_ctr_aes128_tv_template[]`.
- `drbg_nopr_sha256_tv_template[]`.
- `drbg_nopr_hmac_sha256_tv_template[]`.
- `drbg_nopr_hmac_sha512_tv_template[]`.
- `drbg_nopr_ctr_aes192_tv_template[]`.
- `drbg_nopr_ctr_aes256_tv_template[]`.
- `drbg_nopr_ctr_aes128_tv_template[]`.
- `cast5_tv_template[]`, `cast5_cbc_tv_template[]`, and `cast5_ctr_tv_template[]`.
- `arc4_tv_template[]`.
- `tea_tv_template[]`, `xtea_tv_template[]`, and `xeta_tv_template[]`.
- `khazad_tv_template[]`.
- `anubis_tv_template[]` and `anubis_cbc_tv_template[]`.
- `fcrypt_pcbc_tv_template[]`.
- `camellia_cmac128_tv_template[]`.
- `camellia_tv_template[]`, `camellia_cbc_tv_template[]`, `camellia_ctr_tv_template[]`, `camellia_lrw_tv_template[]`, and `camellia_xts_tv_template[]`.
- `seed_tv_template[]`.
- `aria_tv_template[]`.
- Start of `aria_cbc_tv_template[]`, continuing into the next chunk.

## Control Flow

There is no direct control flow in this chunk. The observable control path is external:

1. The test manager maps an algorithm name and mode to one of these template arrays.
2. It allocates the appropriate transform type, sets `.key` with `.klen`, applies `.iv` when the mode needs one, and feeds plaintext, ciphertext, associated data, or DRBG material from each vector.
3. It compares produced bytes against `.ctext`, `.ptext`, `.digest`, or `.expected` depending on transform type.
4. For AEAD vectors with `.novrfy = 1`, decrypt/verify is expected to fail rather than produce authenticated plaintext.
5. For stateful cipher modes, `.iv_out` verifies that the implementation updates the IV/counter to the expected post-operation value.

The ordering inside each array is therefore semantically important: each initializer is one test case, and the containing array bounds determine how many cases external code executes.

## State

All state visible here is immutable compile-time fixture data:

- Keys cover multiple legal key sizes, including AES/Camellia 128/192/256-bit forms, AEAD-with-salt key lengths for RFC4106/RFC4309/RFC7539 ESP variants, CAST5 variable-length keys, and Camellia LRW/XTS combined key material.
- IVs/nonces cover all-zero values, standards-derived values, packet-style ESP nonces, and counter boundary cases.
- Associated data covers AEAD authentication-only inputs, ESP header-like inputs, empty associated data, and non-block-aligned lengths.
- Length fields are part of the test contract. Several vectors use zero-length plaintext, zero-length associated data, partial-block plaintext, long 496/512/1008/1011-byte cipher payloads, and authentication-tag-only ciphertext.
- DRBG vectors model internal generation state indirectly through entropy, reseed/prediction-resistance entropy, personalization strings, additional inputs, and expected output lengths.

No mutable global variables are defined in this range.

## Dependencies

This chunk depends on definitions outside the range:

- Struct declarations for `aead_testvec`, `drbg_testvec`, `cipher_testvec`, and `hash_testvec` appear earlier in `testmgr.h`.
- Shared fixture constants such as `zeroed_string` are defined outside this chunk.
- Algorithm-to-template binding is elsewhere in `testmgr.h` or `testmgr.c`; these static arrays are not self-registering.
- The test execution semantics for `.novrfy`, `.iv_out`, `.alen`, `.clen`, `.expectedlen`, and DRBG fields are implemented outside this header.

It also references external vector sources in comments: McGrew/Viega GCM material, RFC3610, RFC4106/4309/4543-style ESP cases, RFC7539 ChaCha20-Poly1305, NIST SP800-90A DRBG CAVP/ACVP material, RFC2144 CAST5, OpenSSL ARC4 vectors, Crypto++ generated vectors, SUPERCOP AEGIS-128 output, Arla/OpenAFS FCrypt material, and Camellia CMAC draft vectors.

## Risks And Edge Cases

- The chunk starts mid-initializer for `aes_ctr_rfc3686_tv_template[]`. Reviewing this chunk alone cannot validate that the preceding `.key`, `.iv`, `.ptext`, and array opener are intact.
- The chunk ends mid-array in `aria_cbc_tv_template[]`. The visible ARIA-CBC vectors are only the beginning of that template, and the array close is outside this chunk.
- Byte-string length fields are high-risk maintenance points. A mismatch between `.plen`, `.clen`, `.len`, `.alen`, or `.expectedlen` and the literal byte count can produce false failures or missed coverage.
- AEAD negative tests rely on `.novrfy = 1`. Accidentally removing or moving these flags would invert expected behavior for authentication-failure vectors.
- Stateful cipher vectors with `.iv_out` are sensitive to mode-specific post-operation state. These are especially relevant for CBC/CTR tests, including counter wrap and partial-block cases.
- DRBG vectors cast string literals to `unsigned char *`; they are fixture inputs, but the cast hides constness and relies on consumers not mutating them.
- Several algorithms in this range are legacy or niche (`ARC4`, `TEA`, `XTEA`, `XETA`, `Khazad`, `Anubis`, `FCrypt`). Their presence is test coverage, not a recommendation of cryptographic strength.
- Large generated vectors create merge-conflict and transcription risk. The compiler will accept many malformed byte-string changes unless length fields or expected outputs expose them during tests.

## Unresolved Cross-Chunk References

- `aes_ctr_rfc3686_tv_template[]` begins before line 19879 and must be merged with the previous chunk to understand the complete AES CTR RFC3686 test set.
- `aria_cbc_tv_template[]` continues after line 27109 and must be merged with the next chunk to know all ARIA-CBC cases and the final array boundary.
- The relation between these arrays and algorithm names in the test manager table is outside this chunk.
- Struct field comments and exact semantics for special fields such as `.novrfy`, `.iv_out`, and DRBG prediction-resistance fields are outside this chunk.

