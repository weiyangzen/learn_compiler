# Research: sources/bpf-next/arch/arm64/crypto/ghash-ce-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/ghash-ce-core.S`
- Purpose: ARMv8 Crypto Extensions AES-GCM fast path: PMULL-based GHASH plus 4-way AES-CTR encrypt/decrypt and tag generation/verification. It is a low-level backend for the C AEAD glue.
- Important symbols: `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, `pmull_gcm_decrypt`, and locals `pmull_gcm_ghash_4x`, `pmull_gcm_enc_4x`; macros `__pmull_pre_p64`, `__pmull_reduce_p64`, `enc_block`, `pmull_gcm_do_crypt`. Dependencies include PMULL/AES instructions and `.Lpermute_table` for short-tail packing. Risks/study notes: decryption authenticates before plaintext store ordering is complete inside the fused loop, so follow control flow carefully; short-input handling intentionally performs overlapping/possibly pre-start loads, and the comment makes that ABI assumption explicit.
