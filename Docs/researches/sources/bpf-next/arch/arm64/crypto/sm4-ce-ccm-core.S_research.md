# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-core.S`
- Purpose: SM4-CCM assembly backend implementing CBC-MAC update, final tag masking with `ctr0`, and combined encrypt/decrypt loops using ARMv8 SM4 instructions.
- Important symbols: `sm4_ce_cbcmac_update`, `sm4_ce_ccm_final`, `sm4_ce_ccm_enc`, `sm4_ce_ccm_dec`, plus `inc_le128`. It depends on `sm4-ce-asm.h` macros and manual `sm4e` opcode encoding. Risks/study notes: encryption and decryption tail-byte loops update MAC differently (`MAC ^= input` vs `MAC ^= output`), which is correct for CCM but easy to mistake; counter state is stored back only on block paths, not immediate tail-return paths.
