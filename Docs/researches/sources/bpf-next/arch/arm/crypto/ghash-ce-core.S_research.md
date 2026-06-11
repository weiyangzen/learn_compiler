# Research: sources/bpf-next/arch/arm/crypto/ghash-ce-core.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/ghash-ce-core.S`
Purpose: PMULL-accelerated GHASH and fused AES-GCM assembly core for ARMv8 Crypto Extensions on 32-bit ARM.

Important symbols/configuration: `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, `pmull_gcm_decrypt`, `pmull_gcm_enc_final`, `pmull_gcm_dec_final`; macro `ghash_update` optionally fuses AES-CTR encryption/decryption of 1x or 4x blocks while updating GHASH. Reduction uses carry-less multiply and polynomial reduction with `0xe1`.

Dependencies/integration: Consumed by `ghash-ce-glue.c`; expects `struct gcm_key` layout with precomputed `h[4][2]`, AES round keys, rounds count, IV/counter inputs.

Risks/study notes: This is a fused crypto datapath with multiple calling conventions hidden in macros. Correctness depends on reflected GHASH key representation and exact tail/tag permutation logic in finalization routines.
