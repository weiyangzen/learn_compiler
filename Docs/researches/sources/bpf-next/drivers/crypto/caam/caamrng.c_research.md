# Research: sources/bpf-next/drivers/crypto/caam/caamrng.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamrng.c`
- Purpose: implements a hardware RNG provider for the Linux `hwrng` framework, using CAAM job rings for synchronous reads and a `kfifo` plus workqueue refill path for nonblocking reads.
- Important symbols: `struct caam_rng_ctx` owns the `hwrng`, JR device, two descriptors, worker, and FIFO. `caam_rng_read_one()` always requests `CAAM_RNG_MAX_FIFO_STORE_SIZE` bytes, submits a JR job, and returns either an error or the byte count. `caam_read()` switches between direct blocking reads and FIFO-backed async reads.
- Dependencies: `linux/hw_random.h`, DMA APIs, `kfifo_dma_in_prepare/finish`, workqueues, JR enqueue/completion flow, and capability detection through `caam_drv_private`.
- Integration role: `caam_rng_init(struct device *ctrldev)` is controller-scoped setup guarded by `devres_open_group`; it registers `"rng-caam"` with `devm_hwrng_register()`, and `jr.c` conditionally tears it down on JR removal/PM events if that JR was used for hwrng.
- Risks: `caam_rng_read_one()` ignores the caller’s `len` and hard-sets it to 16 bytes, so callers asking for smaller buffers rely on surrounding code to pass storage large enough. Async refill uses `sg_virt(&sg[0])` from `kfifo_dma_in_prepare()`, which is efficient but tightly coupled to FIFO scatterlist behavior. Error handling in async refill drops failures silently.
- Study notes: the optional `CONFIG_CRYPTO_DEV_FSL_CAAM_RNG_TEST` block is a built-in smoke test only; it is not a formal entropy quality test.
