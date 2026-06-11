# Research: sources/bpf-next/lib/crypto/aescfb.c

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/aescfb.c`
Minimal AES-CFB wrapper built on top of `aes_encrypt()` and `crypto_xor_cpy()`. `aescfb_encrypt()` uses the previous ciphertext (or IV) as the next AES input, while `aescfb_decrypt()` uses a two-buffer keystream pipeline so in-place decryption does not clobber the next ciphertext block before it is encrypted. Integration depends only on AES key preparation/encryption primitives and includes self-tests under `CONFIG_CRYPTO_SELFTESTS` with NIST-derived vectors. Risk is low and mostly around the partial-block/in-place semantics, which this code handles explicitly.
