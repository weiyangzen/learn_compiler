# Research: sources/bpf-next/drivers/crypto/chelsio/chcr_crypto.h

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/chcr_crypto.h`
Per-algorithm/request context header for CHCR: it defines crypto mode constants, subtype encodings, queue/IV/hash sizing, and all major runtime structs such as `ablk_ctx`, `chcr_aead_ctx`, `chcr_ahash_req_ctx`, `chcr_skcipher_req_ctx`, and `chcr_alg_template`. Important integration points are the subtype mask values, `VERIFY_HW/VERIFY_SW`, the flexible-layout context unions (`__crypto_ctx`, `__aead_ctx`), and the prototypes for DMA/SG helpers implemented in `chcr_algo.c`. Dependencies are Linux crypto request types and Chelsio transport structs; this header is the shared contract between registration code, request handlers, and WR builders. Risk area is layout sensitivity: several contexts embed flexible arrays and fallback request structs at the tail, so size/alignment assumptions directly affect reqsize calculations and memory safety.
