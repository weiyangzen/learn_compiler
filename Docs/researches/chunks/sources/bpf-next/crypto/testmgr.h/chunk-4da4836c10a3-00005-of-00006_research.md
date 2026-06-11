## `sources/bpf-next/crypto/testmgr.h`

This chunk is a data-heavy portion of the kernel crypto test vector catalog. It is almost entirely `static const` test templates that encode known-answer tests for symmetric ciphers and AEAD modes, with one truncated tail from a preceding array and then full definitions for ARIA CTR/GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum variants.

**Important symbols and configuration**
- `aria_ctr_tv_template[]`: `struct cipher_testvec` cases for ARIA in CTR mode. Visible coverage spans `klen` 16/24/32 and many plaintext lengths.
- `aria_gcm_tv_template[]`: `struct aead_testvec` cases for ARIA-GCM with `.assoc/.alen`, `.plen`, and `.clen`, showing authenticated-encryption coverage.
- `chacha20_tv_template[]`: ChaCha20 vectors, including RFC7539-labeled cases and a very long “self-made” stream test (`.len = 1281`).
- `xchacha20_tv_template[]`: XChaCha20 vectors sourced from libsodium and draft/IETF material, including derived vectors and long-stream cases.
- `xchacha12_tv_template[]`: same pattern as XChaCha20 but for the reduced-round XChaCha12 variant, with a comment stating ciphertexts were recomputed using a modified libsodium.
- `adiantum_xchacha12_aes_tv_template[]` and `adiantum_xchacha20_aes_tv_template[]`: Adiantum test vectors using `struct cipher_testvec`, with comments attributing vectors to Google’s Adiantum repository.
- Common fields visible across templates: `.key`, `.klen`, `.iv`, `.ptext`, `.ctext`, `.len`, and for AEAD `.assoc`, `.alen`, `.plen`, `.clen`.

**Dependencies and integration role**
- Depends on visible test-vector struct layouts: `struct cipher_testvec` and `struct aead_testvec`.
- Integration is purely data-driven in this chunk: these arrays are meant to be consumed by a separate crypto test harness elsewhere in the file or subsystem.
- Comments tie vectors to external standards/tools: RFC7539, libsodium, an XChaCha draft, and Google Adiantum. That matters for traceability and regression checking.

**Risks**
- Extremely large inline hex blobs are error-prone to edit or review manually; a one-byte mistake silently invalidates a test.
- The file is header-based and `static const`, so it likely duplicates large binary blobs into compilation units that include it; that trades runtime simplicity for build-size cost.
- Some vectors are explicitly “derived” or “self-made,” so maintainers must preserve the derivation rationale in comments; otherwise provenance becomes hard to audit.
- The chunk begins mid-array, so any local reasoning about the immediately preceding template is incomplete.

**Study notes**
- ARIA coverage here is mode-focused: CTR and GCM, with broad length and key-size variation.
- ChaCha-family coverage checks both canonical standard vectors and long-stream behavior, which is useful for counter/position handling bugs.
- XChaCha vectors emphasize extended nonce handling; the visible IVs are larger than standard ChaCha20 nonces.
- Adiantum cases are especially valuable because they exercise a composed construction rather than a single primitive, increasing integration-test value.
