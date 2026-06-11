# Research: sources/bpf-next/arch/arm64/crypto/sm4-neon-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-neon-glue.c`
- Purpose: Registers lower-priority NEON fallback skciphers for SM4 ECB/CBC/CTR.
- Important symbols/config: `sm4_setkey`, `sm4_ecb_do_crypt`, `sm4_cbc_encrypt` (scalar loop), `sm4_cbc_decrypt`, `sm4_ctr_crypt`, and `sm4_algs[]`. Dependencies include generic `sm4_expandkey`, SIMD wrappers, and the NEON assembly helpers. Risks/study notes: CBC encrypt is scalar while decrypt/CTR are vectorized, so performance characteristics differ by direction; unlike the CE driver, init has no explicit CPU feature check beyond ordinary module loading.
