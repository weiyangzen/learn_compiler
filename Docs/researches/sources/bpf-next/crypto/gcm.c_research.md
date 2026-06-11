# Research: sources/bpf-next/crypto/gcm.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/gcm.c`
- Purpose: implements GCM AEAD plus RFC 4106 and RFC 4543 wrappers as crypto templates. It composes an underlying CTR skcipher with GHASH/`ghash-lib`, building template instances like `gcm(cipher)`, `rfc4106(gcm)`, and `rfc4543(gcm)`.
- Important symbols: `crypto_gcm_ctx` holds child CTR transform and precomputed GHASH key; `crypto_gcm_setkey()` derives GHASH subkey `H` by encrypting a zero block with CTR child; `gcm_hash()` computes GHASH over AAD, ciphertext, and length block; `crypto_gcm_encrypt()`/`decrypt()` stage request-private scatterlists and synthesize/verify tags. RFC wrappers split key material into nonce suffix plus child key and rewrite IV/AAD layout.
- Dependencies/integration: heavy use of AEAD/skcipher spawn APIs, scatterwalk helpers, async callbacks, and GHASH library primitives. `crypto_gcm_create_common()` validates that the spawned cipher is `ctr(...)` with 16-byte IV and stream-style blocksize 1.
- Risks/study notes: correctness depends on precise scatterlist forwarding/chaining, authsize checks, and request-context alignment. RFC 4106/4543 wrappers are worth studying for ESP-style AAD/IV transformations; they do not reimplement GCM, they adapt wire-format expectations onto a child AEAD.
