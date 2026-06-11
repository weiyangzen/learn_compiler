# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-des3.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-des3.c`
Purpose: skcipher 3DES ECB/CBC frontend for CCP v5+. Important symbols: `ccp_des3_setkey()`, `ccp_des3_crypt()`, `des3_algs[]`, `ccp_register_des3_algs()`. Dependencies: DES3 key verifier, skcipher API, CCP DES3 engine. Integration role: mirrors AES frontend structure but with v5-only registration and DES3-specific mode/type fields. Risks/study notes: supports only 168-bit DES3 keys; no fallback path despite `CRYPTO_ALG_NEED_FALLBACK`; IV update mirrors CBC behavior.
