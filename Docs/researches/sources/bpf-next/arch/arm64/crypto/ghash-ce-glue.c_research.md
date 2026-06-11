# Research: sources/bpf-next/arch/arm64/crypto/ghash-ce-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/ghash-ce-glue.c`
- Purpose: Registers `gcm(aes)` and `rfc4106(gcm(aes))` AEADs backed by the PMULL/AES assembly core. It handles key setup, GHASH subkey table generation, AAD hashing, scatterwalk traversal, and tag copy/compare.
- Important symbols/config: `arm_ghash_key`, `gcm_aes_ctx`, `ghash_reflect`, `gcm_aes_setkey`, `gcm_encrypt`, `gcm_decrypt`, RFC4106 helpers, and `gcm_aes_algs[]`. Feature gating requires `ASIMD` and `PMULL`; AES key schedule uses `aes_prepareenckey`. Risks/study notes: GHASH table derivation is manual and endian-sensitive; decrypt returns `-EBADMSG` only after the walk completes, so plaintext may have been written before tag failure, matching normal kernel AEAD behavior.
