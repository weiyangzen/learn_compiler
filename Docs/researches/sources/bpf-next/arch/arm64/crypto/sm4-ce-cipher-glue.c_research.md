# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-glue.c`
- Purpose: Registers the simple block cipher algorithm `sm4`/`sm4-ce` with Crypto Extensions acceleration and software fallback when SIMD is unavailable.
- Important symbols/config: `sm4_ce_setkey`, `sm4_ce_encrypt`, `sm4_ce_decrypt`, `sm4_ce_alg`, `module_cpu_feature_match(SM4, ...)`. It depends on generic `sm4_expandkey` and the assembly `sm4_ce_do_crypt`. Risks/study notes: fallback and accelerated paths use different implementations but share the same key schedule type, so behavioral equivalence depends on exact schedule format compatibility.
