# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-sha.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-sha.c`
Purpose: async SHA and HMAC-SHA frontend for CCP. Important symbols: `ccp_do_sha_update()`, request export/import, `ccp_sha_setkey()`, `ccp_register_sha_alg()`, `ccp_register_hmac_alg()`, `sha_algs[]`. Dependencies: ahash API, software shash fallback for HMAC key hashing, CCP SHA engine. Integration role: buffers partial blocks, tracks `msg_bits`, submits chained updates with optional OPAD use for HMAC finalization, and auto-registers HMAC variants per SHA algorithm. Risks/study notes: like CMAC, the engine cannot handle zero-length final directly; HMAC setup stores padded key material in context; cleanup depends on request completion to free SG tables.
