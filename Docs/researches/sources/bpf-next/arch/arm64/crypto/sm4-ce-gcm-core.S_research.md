# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-core.S`
- Purpose: SM4-GCM fused assembly backend combining SM4-CTR and PMULL GHASH, plus GHASH table setup. It mirrors the AES GCM design but with SM4 encryption.
- Important symbols: `sm4_ce_pmull_ghash_setup`, `pmull_ghash_update`, `sm4_ce_pmull_gcm_enc`, `sm4_ce_pmull_gcm_dec`; macros `PMUL_128x128`, `REDUCTION`, `GTAG_HASH_LENGTHS`, `inc32_le128`. Dependencies are `sm4-ce-asm.h`, PMULL support, and precomputed H/H^2/H^3/H^4 tables. Risks/study notes: encrypt and decrypt use different batching widths (4x vs 3x) to balance registers; GHASH bit-order conversion uses `rbit`, so endian/bit reflection is fundamental to understanding correctness.
