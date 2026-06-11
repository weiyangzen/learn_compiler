# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto.h

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto.h`
Purpose: shared crypto frontend types and declarations for CCP algorithms. Important symbols: wrapper structs for registered algs, `struct ccp_ctx` union, per-alg/per-request context structs, helper accessors `ccp_crypto_skcipher_alg()`/`ccp_crypto_ahash_alg()`, registration prototypes. Dependencies: Linux crypto APIs and `linux/ccp.h`. Integration role: central contract between `ccp-crypto-main.c` and per-algorithm files; also encodes request-context memory layout expectations used by init functions. Risks/study notes: several contexts embed large buffers and fallback requests; DMA padding uses both `CRYPTO_DMA_PADDING` and `crypto_dma_padding()` across files, so consistency is worth checking.
