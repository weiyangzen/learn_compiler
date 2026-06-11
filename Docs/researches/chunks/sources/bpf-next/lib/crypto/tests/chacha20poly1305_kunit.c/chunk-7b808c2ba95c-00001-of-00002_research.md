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
