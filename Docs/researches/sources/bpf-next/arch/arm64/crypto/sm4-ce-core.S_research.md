# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-core.S`
- Purpose: Main SM4 Crypto Extensions backend for key expansion, ECB/CBC/CTR/XTS, CBC-CTS, and MAC update. This is the central performance implementation used by multiple glue modules.
- Important symbols: `sm4_ce_expand_key`, `sm4_ce_crypt`, `sm4_ce_cbc_*`, `sm4_ce_ctr_enc`, `sm4_ce_xts_*`, `sm4_ce_mac_update`; helper macros `tweak_next`, `inc_le128`; rodata masks `.Lbswap128_mask` and `.Lcts_permute_table`. Risks/study notes: XTS and CTS use overlapping loads/stores and table-based byte selection for stolen blocks; MAC update has `enc_before`/`enc_after` flags that change whether the digest is encrypted around the block sequence, so callers must match the exact CMAC/XCBC/CBC-MAC protocol.
