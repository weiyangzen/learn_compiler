# Chunk Research: chunk_1d81dab18f82_0005

Source path: `sources/linux/crypto/testmgr.h`
Line range: 27110-33819

## Scope

This chunk covers a data-only section of Linux's crypto test manager header. It starts inside `aria_cbc_tv_template[]`, continues through complete ARIA CTR and ARIA GCM templates, ChaCha20/XChaCha stream-cipher templates, XChaCha12 templates, and Adiantum templates, then ends inside a long `adiantum_xchacha20_aes_tv_template[]` ciphertext literal.

The chunk contains no executable functions, macros, or control statements. Its API surface is the set of `static const` test-vector arrays consumed by the crypto test manager: `struct cipher_testvec` arrays for cipher/skcipher algorithms and one `struct aead_testvec` array for ARIA-GCM.

## APIs And Data Contracts

- `aria_cbc_tv_template[]` is already open when the chunk begins. Visible entries provide ARIA-CBC vectors with 16-byte IVs, `key` sizes of 16, 24, and 32 bytes, plaintext/ciphertext buffers, and `.len` values stepping by 16 bytes from the partial 48-byte entry through 160-byte entries.
- `aria_ctr_tv_template[]` is complete in this chunk. It follows the same `struct cipher_testvec` shape but represents ARIA in CTR mode, with 16-byte IV/counter inputs and key lengths of 16, 24, and 32 bytes. Each key-size group has vector lengths from 16 to 160 bytes in 16-byte increments.
- `aria_gcm_tv_template[]` is complete in this chunk and uses `struct aead_testvec`. It has two ARIA-GCM authenticated-encryption vectors: one 128-bit key and one 256-bit key. Both include a 12-byte IV, 12 bytes of associated data, 160-byte plaintext, and 176-byte ciphertext+authentication tag output.
- `chacha20_tv_template[]` is complete in this chunk. It includes RFC7539 Appendix A.2 vectors and one self-made long-data vector. The visible lengths are 64, 375, 127, and 1281 bytes with 32-byte keys and 16-byte IV/counter inputs in the Linux test-vector format.
- `xchacha20_tv_template[]` is complete in this chunk. It includes short zero/plaintext vectors, vectors mirroring the ChaCha20 test material under XChaCha20 nonces, and an IETF draft XChaCha test vector. Visible lengths include 29, 91, 64, 375, 127, 1281, and 304 bytes.
- `xchacha12_tv_template[]` is complete in this chunk. Comments state it reuses the XChaCha20 plaintext/nonce material but recomputes ciphertext with XChaCha12 using modified libsodium. It has the same visible length set as XChaCha20: 29, 91, 64, 375, 127, 1281, and 304 bytes.
- `adiantum_xchacha12_aes_tv_template[]` is complete in this chunk. It contains Adiantum vectors from Google's Adiantum repository with 32-byte keys, 32-byte IV/tweak values, and lengths 16, 31, 128, 512, 1536, and 4096 bytes.
- `adiantum_xchacha20_aes_tv_template[]` begins in this chunk. The visible complete entries cover lengths 16, 31, 128, 512, and 1536 bytes, then the chunk continues into the 4096-byte vector and stops mid-`.ctext` string at line 33819.

For `struct cipher_testvec`, the recurring fields are `.key`, `.klen`, `.iv`, `.ptext`, `.ctext`, and `.len`. For `struct aead_testvec`, the relevant fields are `.key`, `.klen`, `.iv`, `.assoc`, `.alen`, `.ptext`, `.plen`, `.ctext`, and `.clen`.

## Control Flow

There is no local runtime control flow. The effective control flow is external: testmgr code later selects one of these template arrays by algorithm name, iterates over its entries, sets the key and IV/tweak, encrypts/decrypts or authenticates, and compares produced output against the embedded expected bytes.

Within the data, ordering is meaningful. The ARIA CBC/CTR templates group cases by key length and increasing input length. The ChaCha/XChaCha templates mix standard-reference vectors with longer regression vectors. The Adiantum templates progress from minimum and odd-size inputs to large-sector-size inputs, including 4096-byte cases that exercise block processing across many internal chunks.

## State And Invariants

- All arrays are `static const`, so the chunk contributes immutable compile-time state to the test manager.
- Plaintext and ciphertext byte-string sizes are intended to match `.len` for `struct cipher_testvec` entries. For AEAD entries, plaintext size is represented by `.plen`, while `.clen` includes ciphertext plus authentication tag.
- ARIA-CBC and ARIA-CTR vectors use ARIA-supported key sizes: 16, 24, and 32 bytes.
- ChaCha20, XChaCha20, XChaCha12, and Adiantum vectors consistently use 32-byte keys.
- ARIA-GCM vectors use a 12-byte IV and 12-byte associated data in both visible cases, with ciphertext length 16 bytes longer than plaintext, consistent with a 16-byte GCM tag.
- Adiantum vectors use 32-byte IV/tweak strings in the test data. The large 1536-byte and 4096-byte entries are especially sensitive to exact byte counts because a missing or extra string fragment would compile but fail runtime tests.

## Dependencies

- The declarations depend on `struct cipher_testvec` and `struct aead_testvec`, which are defined earlier in `testmgr.h` or surrounding test manager code.
- The arrays are consumed by Linux crypto self-test logic, primarily the test manager that maps algorithm names and driver templates to these vector arrays.
- Correctness depends on implementations of ARIA ECB/CBC/CTR/GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum with XChaCha12/XChaCha20 plus AES.
- Some vectors depend on external specifications or reference sources named in local comments: RFC7539 for ChaCha20, an XChaCha IETF draft for one XChaCha20 vector, modified libsodium for XChaCha12 recomputation, and Google's Adiantum repository for Adiantum vectors.
- The chunk assumes the C compiler concatenates adjacent string literals exactly and preserves embedded NUL bytes in string constants.

## Risks

- Chunk-boundary risk: line 27110 begins inside the third ARIA-CBC vector's `.ptext` literal. The key, IV, and beginning of that plaintext are outside this chunk.
- Chunk-boundary risk: line 33819 ends inside the 4096-byte `adiantum_xchacha20_aes_tv_template[]` `.ctext` literal. The rest of the ciphertext, the `.len = 4096`, and the closing braces are outside this chunk.
- Data corruption risk is high because most entries are large hexadecimal string literals. A one-byte edit, missing quote, or incorrect `.len`/`.plen`/`.clen` silently changes the test oracle or creates a compile/runtime mismatch.
- The repeated ARIA vector structure makes copy/paste errors plausible: a key, IV, plaintext, ciphertext, or length from one key-size group could be accidentally paired with another.
- AEAD vectors must keep authentication tag bytes in `.ctext` and reflect them through `.clen`; treating `.clen` as plaintext length would invalidate ARIA-GCM tests.
- Long ChaCha/XChaCha and Adiantum vectors stress counter carry and multi-block processing. Truncating these literals, especially around chunk boundaries, would weaken coverage or create hard-to-read failures.
- Commented provenance is not machine-checked. The generated or self-made vectors rely on trust in the cited reference calculations.

## Unresolved Cross-Chunk References

- The beginning of `aria_cbc_tv_template[]`, including its declaration and first two complete vectors, is before line 27110.
- The closing portion of the final 4096-byte `adiantum_xchacha20_aes_tv_template[]` entry continues after line 33819.
- Definitions of `struct cipher_testvec`, `struct aead_testvec`, and any helper constants used elsewhere in `testmgr.h` are outside this chunk.
- The test manager tables that bind algorithm names to these templates are outside this line range.
- The actual crypto implementations under test, including ARIA, GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum internals, are outside this chunk.
- Any per-algorithm test counts or `ARRAY_SIZE(...)` users for these templates are outside this chunk and must be consulted to know exactly how many vectors each algorithm registers.
