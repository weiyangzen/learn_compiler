# Research: sources/bpf-next/lib/crypto/chacha20poly1305.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/chacha20poly1305.c`
- Purpose: software implementation of ChaCha20-Poly1305 and XChaCha20-Poly1305 AEAD, including linear-buffer and scatterlist in-place paths.
- Important symbols/config: `chacha_load_key()`, `xchacha_init()`, `__chacha20poly1305_encrypt()`, `__chacha20poly1305_decrypt()`, and `chacha20poly1305_crypt_sg_inplace()`. Uses `POLY1305_KEY_SIZE`, `POLY1305_DIGEST_SIZE`, `XCHACHA20POLY1305_NONCE_SIZE`.
- Dependencies/integration: composes `chacha20_crypt()`, `hchacha_block()`, Poly1305 init/update/final, `crypto_memneq()`, `ZERO_PAGE(0)` padding, and scatterlist iterators. Exports encrypt/decrypt APIs for both contiguous and SG callers.
- Risks/study notes: decrypt authenticates before decrypting the payload in the contiguous path; SG path has tricky logic around partial blocks and MAC storage across SG boundaries. Sensitive buffers and key material are explicitly zeroed.
