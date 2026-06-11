# Research: sources/bpf-next/arch/arm/crypto/aes-ce-core.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/aes-ce-core.S`
Purpose: ARMv8 Crypto Extensions assembly core for AES ECB/CBC/CTS/CTR/XTS on 32-bit ARM with crypto-capable NEON.

Important symbols/configuration: Internal kernels `aes_encrypt`, `aes_decrypt`, `*_4x`; exported entry points `ce_aes_ecb_*`, `ce_aes_cbc_*`, `ce_aes_cbc_cts_*`, `ce_aes_ctr_encrypt`, `ce_aes_xts_*`, plus helpers `ce_aes_sub` and `ce_aes_invert`. Uses `AESE/AESD/AESMC/AESIMC` and optimized 4-block batching.

Dependencies/integration: Called from `aes-ce-glue.c`; expects round keys laid out as standard AES key schedule and rounds count in `r3`.

Risks/study notes: CTR path includes a documented Cortex-A57/A72 erratum workaround by carefully constructing counters. XTS and CTS code use permutation tables in `.rodata`; tail handling is nontrivial and worth tracing alongside glue code.
