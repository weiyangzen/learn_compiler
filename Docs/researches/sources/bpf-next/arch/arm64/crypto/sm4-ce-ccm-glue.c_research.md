# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-glue.c`
- Purpose: CCM AEAD glue for SM4-CE, responsible for key expansion, RFC/NIST CCM formatting, AAD CBC-MAC accumulation, streaming data walk, and final tag copy/compare.
- Important symbols/config: `ccm_setkey`, `ccm_setauthsize`, `ccm_format_input`, `ccm_calculate_auth_mac`, `ccm_crypt`, `sm4_ccm_alg`. Dependencies include `sm4-ce.h`, `scatterwalk`, `skcipher_walk`, and `scoped_ksimd()`. Risks/study notes: `ccm_setauthsize` only enforces even and `>=4` here; `ccm_format_input` truncates `L` to 4 because Linux message length is `u32`, so this implementation is intentionally bounded by kernel API size rather than full CCM theoretical range.
