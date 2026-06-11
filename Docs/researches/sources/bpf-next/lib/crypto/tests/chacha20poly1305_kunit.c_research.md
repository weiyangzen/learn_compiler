# Research: sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c/chunk-7b808c2ba95c-00001-of-00002_research.md` |
| 2 | 262144-395033 | `Docs/researches/chunks/sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c/chunk-7b808c2ba95c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7b808c2ba95c-00001-of-00002`

## `sources/bpf-next/lib/crypto/tests/chacha20poly1305_kunit.c`

Partial KUnit test source for the kernel ChaCha20-Poly1305 implementation. The visible chunk is dominated by static test-vector data for AEAD encryption and the beginning of decryption-vector data; no executable test functions are visible in this chunk.

Purpose: provide known-answer coverage for `crypto/chacha20poly1305.h` against RFC7539-style vectors, generated reference vectors, and Wycheproof-derived edge cases. The vectors exercise empty plaintext/AAD, short and long plaintexts, 8-byte and 12-byte nonces, large associated-data inputs, all-zero/all-`0xff` patterns, special authentication tags, integer-overflow-oriented cases, and Poly1305 intermediate-sum edge cases.

Important symbols:
- `struct chacha20poly1305_testvec`: stores pointers to `input`, `output`, `assoc`, `nonce`, `key`, plus lengths `ilen`, `alen`, `nlen`, and a `failure` flag.
- `enc_inputNNN`, `enc_outputNNN`, `enc_assocNNN`, `enc_nonceNNN`, `enc_keyNNN`: static byte arrays for encryption known-answer tests.
- `chacha20poly1305_enc_vectors[]`: table of 118 visible encryption vectors, each using `sizeof(...)` to bind lengths to the arrays.
- `dec_input001`: decryption vector data begins at the end of the chunk but is truncated, so the decryption table/test logic is not visible here.

Dependencies:
- Crypto APIs: `<crypto/chacha20poly1305.h>`, `<crypto/chacha.h>`, `<crypto/poly1305.h>`.
- Test framework: `<kunit/test.h>`.
- Kernel support headers: unaligned access, init, mm, kernel, slab.
- The visible code depends on kernel fixed-width aliases such as `u8` and standard `sizeof` compile-time sizing.

Integration role: this file is part of kernel-side crypto self-testing through KUnit. The vector table is likely consumed by test routines later in the file to compare produced ciphertext-plus-tag against `enc_outputNNN`, and to verify decrypt behavior for valid and failing cases. Because the vectors are static const data, they also serve as ABI/algorithm regression anchors for architecture-specific ChaCha20 or Poly1305 implementations.

Risks:
- The chunk is data-heavy and manually indexed; a mismatched `enc_inputNNN`/`enc_outputNNN`/metadata entry would silently test the wrong case unless failures expose it.
- Outputs include ciphertext plus 16-byte Poly1305 tag; changing helper semantics around tag placement would require corresponding test updates.
- Mixed nonce lengths are visible: early generated vectors use 8-byte nonces, Wycheproof/RFC7539 vectors use 12-byte nonces. Test code must dispatch to the correct API semantics based on `nlen`.
- Some Wycheproof vectors intentionally target overflow and Poly1305 carry/reduction behavior; simplifying arithmetic in implementations could break only these edge cases.
- Decryption behavior cannot be fully assessed from this chunk because the decryption vectors and test functions are incomplete.

Study notes:
- Start by mapping `output length == input length + 16` for AEAD tag-bearing vectors.
- Pay attention to comments grouping vectors: RFC7539 baseline, generated reference vectors, Wycheproof misc, integer-overflow checks, special tags, and Poly1305 intermediate-sum cases.
- The `failure` field exists but visible encryption table entries omit it, so it defaults to `false`; failing decrypt/authentication cases may appear in the unseen remainder.
- This is a correctness-regression file, not an implementation file: the important behavior is in how later test routines consume these constants.

### Chunk 2: `chunk-7b808c2ba95c-00002-of-00002`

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
