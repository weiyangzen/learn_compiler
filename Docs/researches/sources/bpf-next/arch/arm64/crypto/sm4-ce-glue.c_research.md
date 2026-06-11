# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-glue.c`
- Purpose: Broad SM4 Crypto Extensions glue registering skcipher modes (`ecb/cbc/ctr/cts-cbc/xts`) and shash MACs (`cmac/xcbc/cbcmac`), all backed by `sm4-ce-core.S`.
- Important symbols/config: exported low-level helpers, `sm4_xts_ctx`, `sm4_mac_tfm_ctx`, `sm4_mac_desc_ctx`, `sm4_setkey`, `sm4_xts_setkey`, `sm4_cbc_cts_crypt`, `sm4_xts_crypt`, MAC setkey/final paths, `sm4_algs[]`, `sm4_mac_algs[]`. Dependencies include `crypto/xts.h`, `scatterwalk`, `skcipher_walk`, and `scoped_ksimd()`. Risks/study notes: `sm4_mac_update` returns leftover byte count rather than buffering internally, so finalizers expect the caller/framework to pass only the tail block; `xcbc(sm4)` reuses `sm4_cmac_finup`, meaning protocol differences are encoded entirely by the precomputed constants.
