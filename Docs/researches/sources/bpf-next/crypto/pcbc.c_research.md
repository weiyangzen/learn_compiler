# Research: sources/bpf-next/crypto/pcbc.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/pcbc.c`
Purpose: `pcbc(<cipher>)` skcipher template implementing propagating CBC. Important symbols: separate encrypt/decrypt helpers for inplace vs out-of-place walking, and `crypto_pcbc_create()` which reuses `skcipher_alloc_instance_simple()`. Dependencies: simple block-cipher wrapper helpers, `crypto_cipher_encrypt_one/decrypt_one`, and skcipher walk API. Integration role: mode wrapper over a raw block cipher. Risks/study notes: PCBC is legacy and niche; IV is updated with both plaintext and ciphertext state, so misuse or partial-block handling bugs would be severe, though this file relies on block-aligned walk semantics.
