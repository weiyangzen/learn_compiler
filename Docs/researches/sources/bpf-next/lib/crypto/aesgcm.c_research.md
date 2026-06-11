# Research: sources/bpf-next/lib/crypto/aesgcm.c

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/aesgcm.c`
Minimal software AES-GCM built from AES-CTR plus GHASH, centered on `aesgcm_expandkey()`, `aesgcm_encrypt()`, and `aesgcm_decrypt()`. `aesgcm_expandkey()` validates tag size, prepares the AES encrypt key, derives GHASH subkey `H` by encrypting the zero block, and stores `authsize`; `aesgcm_mac()` handles associated data, ciphertext/plaintext GHASHing, length block construction, and tag masking with `E(K, J0)`. Dependencies are AES, GHASH, `crypto_gcm_check_authsize()`, and fixed 96-bit IV handling (`GCM_AES_IV_SIZE`) rather than general GHASH-IV derivation. Risks: only the 12-byte IV fast path is supported, the CTR increment safety argument relies on `int len`, and authentication must happen before decrypting, which `aesgcm_decrypt()` correctly enforces.
