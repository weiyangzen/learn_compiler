## `sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c`

This chunk is the latter part of a Linux KUnit test file for ChaCha20-Poly1305 and XChaCha20-Poly1305 helpers. It is dominated by static byte-vector fixtures and ends with the actual KUnit test harness registration.

Purpose: validate encryption, decryption, scatterlist in-place encryption/decryption, XChaCha20-Poly1305 behavior, and optionally exhaustive-ish scatterlist chunk boundary handling. The chunk begins mid-fixture, so earlier declarations such as `struct chacha20poly1305_testvec`, `enc_key001`, and `chacha20poly1305_enc_vectors` are referenced but not visible here.

Important symbols:
- `chacha20poly1305_dec_vectors`: decryption vectors using 8-byte nonces, keys, associated data, ciphertext+tag input, and expected plaintext output. The final entry sets `.failure = true`, meaning authentication/decryption is expected to fail.
- `xchacha20poly1305_enc_vectors` / `xchacha20poly1305_dec_vectors`: one visible XChaCha20-Poly1305 test vector each, using a 24-byte nonce.
- `chacha20poly1305_encrypt_bignonce()`: test-only helper for a 12-byte nonce ChaCha20-Poly1305 path. It constructs the ChaCha state manually, derives the Poly1305 one-time key from block 0, authenticates AAD/ciphertext/lengths, and appends the tag.
- `chacha20poly1305_test_encrypt()`: dispatches visible encrypt tests by nonce length: 8-byte nonces use the library helper, 12-byte nonces use the local test-only helper, other sizes fail the KUnit case.
- `decryption_success()`: normalizes expected pass/fail logic for decrypt tests.
- `test_chacha20poly1305()`: main KUnit test case covering vector encryption/decryption, scatterlist in-place variants, XChaCha variants, and optional slow chunk tests.
- `chacha20poly1305_test_suite`: registers the KUnit suite named `"chacha20poly1305"`.

Dependencies visible in this chunk include KUnit allocation/assertion macros, Linux scatterlist APIs, zero-page access, endian/unaligned helpers, ChaCha state functions, Poly1305 context functions, constants like `POLY1305_DIGEST_SIZE`, `POLY1305_KEY_SIZE`, and `CHACHA20POLY1305_KEY_SIZE`, plus exported crypto helpers such as `chacha20poly1305_encrypt()`, `chacha20poly1305_decrypt()`, `*_sg_inplace()`, and XChaCha equivalents.

Integration role: this is a kernel self-test module, not production crypto code. It exercises the public/internal crypto helpers with known-answer vectors and verifies that scatterlist segmentation does not change authentication/encryption results. The optional `DEBUG_CHACHA20POLY1305_SLOW_CHUNK_TEST` loop is specifically aimed at boundary bugs across 1-3 scatterlist segments.

Risks and caveats:
- The local `chacha20poly1305_encrypt_bignonce()` duplicates crypto construction logic for test purposes; any bug in it could make 12-byte nonce vector failures harder to interpret.
- Test buffers are capped by `MAXIMUM_TEST_BUFFER_LEN = 1 << 12`; visible large vectors appear intended to stay within this bound, but the bound is implicit protection.
- Decryption comparisons use `ilen - POLY1305_DIGEST_SIZE`; malformed vectors shorter than the tag would underflow, though visible vectors all include at least a tag.
- The slow chunk test is gated by `IS_ENABLED(DEBUG_CHACHA20POLY1305_SLOW_CHUNK_TEST)` because it is combinatorially expensive.

Study notes: read this file as a known-answer and API-shape test. The key semantic detail is that encrypted inputs include the 16-byte Poly1305 tag, while plaintext output lengths are `input_len - POLY1305_DIGEST_SIZE` for decrypt cases. Scatterlist tests mutate buffers in place, so the tests copy inputs into `computed_output` or `input` before calling the in-place APIs.
