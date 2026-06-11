# Research: sources/bpf-next/drivers/crypto/starfive/jh7110-hash.c

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/starfive/jh7110-hash.c`
- Purpose: StarFive JH7110 async hash/HMAC driver registering SHA-224/256/384/512 and SM3, plus HMAC variants, through the kernel crypto engine.
- Core flow: `starfive_hash_digest()` is the hardware entrypoint for one-shot hashing. It fills `starfive_cryp_request_ctx`, stores it in `ctx->rctx`, and queues to `crypto_transfer_hash_request_to_engine()`. `starfive_hash_one_request()` resets the block, optionally loads an HMAC key, DMA-pushes each SG segment to the hash FIFO, starts finalization, waits for completion, then reads digest words from `STARFIVE_HASH_SHARDR`.
- Important symbols/config: register block at `STARFIVE_HASH_REGS_OFFSET`; polling helpers `starfive_hash_wait_busy()`, `_wait_hmac_done()`, `_wait_key_done()`; DMA helpers `starfive_hash_dma_init()` / `_xfer()`; HMAC long-key handling via `starfive_hash_setkey()` + `starfive_hash_long_setkey()`. `STARFIVE_HASH_BUFLEN` is `SHA512_BLOCK_SIZE`.
- Integration pattern: incremental API methods `init/update/final/finup/export/import` are delegated to a fallback ahash transform (`ctx->ahash_fbk`), while only `digest` uses hardware. `starfive_hash_init_tfm()` allocates fallback algorithms like `sha256-lib`, `hmac-sha256-lib`, `sm3-lib`.
- Dependencies: Linux crypto engine/ahash core, DMAengine scatterlists, StarFive register definitions and CSR unions from `jh7110-cryp.h`.
- Risks: `ctx->rctx` is stored in the per-TFM context and then consumed later in engine work, which is a concurrency hazard if the same transform serves multiple queued requests. Hardware acceleration is effectively one-shot only; streamed hashing state lives entirely in fallback software, so behavior/perf differs sharply between `digest` and `update/final`.
