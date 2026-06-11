# Research: sources/bpf-next/crypto/chacha.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/chacha.c`
- Registers `chacha20`, `xchacha20`, and `xchacha12` skciphers as wrappers around the library ChaCha routines. `chacha_setkey()` loads a 256-bit key into `chacha_ctx`, `chacha_stream_xor()` uses `skcipher_walk`, and `crypto_xchacha_crypt()` derives a subkey with `hchacha_block()` before constructing the final 128-bit IV.
- Integration is as software stream-cipher backends with blocksize `1` and chunk size `CHACHA_BLOCK_SIZE`. Risks/study notes: encrypt/decrypt are identical XOR streams, `skcipher_walk_done()` only processes full blocks except at the tail, and XChaCha IV slicing is easy to misread without following the comments carefully.
