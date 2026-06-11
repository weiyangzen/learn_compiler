# Research: sources/bpf-next/arch/powerpc/crypto/aes-spe-glue.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes-spe-glue.c`
Purpose: Crypto API glue for SPE-based AES ECB/CBC/CTR/XTS on e500-class PPC. Key symbols: `ppc_aes_ctx`, `ppc_xts_ctx`, `spe_begin/end`, setkey helpers, per-mode walkers, `aes_skcipher_algs[]`. Dependencies: external SPE assembly/key-expansion helpers, Crypto API skcipher/xts/gf128mul/scatterwalk APIs, preemption/SPE state management. Role: registers four skcipher algorithms and chunks work to bounded `MAX_BYTES` windows while SPE is enabled. Risks/study: no generic software fallback is used here; security/performance properties are described in Kconfig rather than enforced in code.
