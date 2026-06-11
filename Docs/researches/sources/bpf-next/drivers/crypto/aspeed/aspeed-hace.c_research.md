# Research: sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.c`
- Purpose: common platform driver for Aspeed HACE, owning MMIO, IRQ, clocks, shared DMA buffers, crypto engines, tasklets, and algorithm registration.
- Important symbols/configuration: OF matches map AST2500 to version `5` and AST2600 to `6`; `aspeed_hace_irq()` demultiplexes `HACE_HASH_ISR` and `HACE_CRYPTO_ISR`; probe allocates hash source buffer, cipher context buffer, cipher source buffer, and AST2600 destination-SG buffer.
- Dependencies: `aspeed-hace.h`, `crypto_engine`, platform/clock/IRQ/device-tree helpers, coherent DMA allocation.
- Integration role: this is the top-level device binding for both HACE hash and symmetric crypto subdrivers; submodules register algorithms through `aspeed_register_hace_{hash,crypto}_algs()`.
- Risks: teardown in `aspeed_hace_remove()` calls `crypto_engine_exit()` through `crypto_engine_exit(hace_dev->crypt_engine_hash)` and `...crypto`, but the local variable name `crypto_engine` can visually obscure which engine is being torn down; all sub-algorithms share fixed-size coherent buffers, so throughput and maximum in-flight work are serialized by design.
- Study notes: the file is mostly lifecycle plumbing; real algorithm behavior lives in `aspeed-hace-crypto.c` and `aspeed-hace-hash.c`, which depend on the tasklet `resume` callback pattern established here.
