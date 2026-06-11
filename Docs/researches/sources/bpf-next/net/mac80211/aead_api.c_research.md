# Research: sources/bpf-next/net/mac80211/aead_api.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aead_api.c`
- Purpose: common AEAD wrapper layer for encrypt/decrypt and key setup, used by higher-level AES-CCM/GCM helpers.
- Important symbols: `aead_encrypt()`, `aead_decrypt()`, `aead_key_setup_encrypt()`, `aead_key_free()`. Both data paths build in-place scatterlists of AAD, payload, and MIC and call `crypto_aead_*`.
- Dependencies: Linux crypto AEAD API, `scatterlist`, atomic allocation (`GFP_ATOMIC`), and authsize/reqsize from the chosen transform.
- Integration role: centralizes request allocation, AAD staging, nonce/IV passing, and authsize handling so protocol wrappers only provide algorithm name and framing.
- Risks/study notes: uses in-place SG buffers and assumes caller-provided `mic`/`data` buffers are sized correctly; decrypt rejects `data_len == 0`; `crypto_alloc_aead(..., CRYPTO_ALG_ASYNC)` explicitly excludes async implementations.
