# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-gcm.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-gcm.c`
Purpose: NX-backed AEAD GCM and RFC4106-GCM implementations. Important symbols: `gcm_aes_nx_set_key()`, RFC4106 nonce-aware setter/authsize checker, AAD processing via `nx_gca()` and `gmac()`, zero-length special case `gcm_empty()`, main data path `gcm_aes_nx_crypt()`, and exported `nx_gcm_aes_alg` / `nx_gcm4106_aes_alg`. Dependencies/integration: uses dual CPBs, request-local IV buffer `nx_gcm_rctx`, per-context stored nonce, scatterlist walkers, and `crypto_memneq` for tag verification. Risks/study notes: decrypt path subtracts authsize from `cryptlen`; empty-message behavior intentionally switches hardware modes; RFC4106 requires `assoclen >= 8`; correctness depends on careful continuation updates of counter, partial auth state, and `S0`.
