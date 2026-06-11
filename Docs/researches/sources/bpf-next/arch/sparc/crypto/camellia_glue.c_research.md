# Research: sources/bpf-next/arch/sparc/crypto/camellia_glue.c

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/crypto/camellia_glue.c`
Purpose: CryptoAPI registration layer around SPARC64 Camellia assembly. Important symbols: `camellia_sparc64_ctx`, `camellia_set_key()`, single-block cipher API hooks, skcipher ECB/CBC wrappers, runtime probe `sparc64_has_camellia_opcode()`, module init/exit. Dependencies: assembly entry points from `camellia_asm.S`, CryptoAPI `crypto_alg` and `skcipher_alg`, FPU state clearing. Integration role: exposes both classic cipher API (`camellia`) and block modes (`ecb(camellia)`, `cbc(camellia)`) backed by hardware opcodes. Risks/study notes: no CTR/other modes here; runtime registration is all-or-nothing, and failure unregisters partially registered algorithms.
