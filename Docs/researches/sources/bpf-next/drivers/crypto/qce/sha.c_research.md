# Research: sources/bpf-next/drivers/crypto/qce/sha.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/sha.c`
- Purpose: QCE ahash/HMAC frontend for SHA1 and SHA256 with DMA offload, buffered update/final handling, state import/export, and HMAC key preprocessing.
- Important symbols/configuration: `qce_sha_saved_state`, algorithm table `ahash_def[]`, standard IV arrays, update/final pipeline in `qce_ahash_update()` / `qce_ahash_final()`, and HMAC key hashing in `qce_ahash_hmac_setkey()`.
- Main flow: `qce_ahash_init()` seeds digest/flags, updates buffer partial blocks and enqueue full blocks, completion copies digest and byte counts from result dump, and final zero-length cases use known constant hashes.
- Dependencies: QCE core/dma/common layers, Linux ahash API, scatterwalk, zero-message hash constants.
- Integration role: async hash provider registered per QCE device; request state is preserved across update/final and import/export.
- Risks/study notes: `qce_ahash_update()` uses `sg_dma_len()` while walking SGs before DMA mapping in this file’s local logic, which is suspicious because DMA lengths are typically not valid until mapping; exact semantics merit close review.
