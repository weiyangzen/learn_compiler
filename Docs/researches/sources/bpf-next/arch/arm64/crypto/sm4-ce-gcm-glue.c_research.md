# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-glue.c`
- Purpose: Registers `gcm(sm4)` AEAD and drives the fused SM4+PMULL assembly. It handles key expansion, GHASH table setup, AAD hashing, request walking, IV formatting, and tag verification.
- Important symbols/config: `sm4_gcm_ctx`, `gcm_setkey`, `gcm_calculate_auth_mac`, `gcm_crypt`, `sm4_gcm_alg`. It depends on SM4 CE key expansion, PMULL GHASH assembly, `scatterwalk`, and requires PMULL at init while `module_cpu_feature_match(SM4, ...)` ensures SM4 instructions. Risks/study notes: init checks PMULL but module loading is also gated by SM4 CPU feature; as with AES-GCM, decrypt compares the tag after processing and may already have produced plaintext.
