# Research: sources/bpf-next/drivers/crypto/img-hash.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/img-hash.c`
Purpose: platform driver for an Imagination Technologies hash accelerator supporting one-shot MD5, SHA1, SHA224, and SHA256 via the async hash API, with DMA/CPU data feed paths and software fallback for streaming operations.

Important symbols/configuration: `struct img_hash_dev` owns device state, IRQ/tasklets, DMA channel, and crypto queue; `struct img_hash_request_ctx` stores per-request digest buffer, SG walk state, and embedded fallback request; `IMG_HASH_DMA_THRESHOLD` selects CPU vs DMA feed. `img_algs[]` registers four `ahash` algorithms.

Dependencies: clocks, DMAengine, scatterlists, IRQs, platform resources, and the kernel `ahash` API. Streaming callbacks (`update`, `final`, `finup`, `export`, `import`) use fallback ahash implementations such as `"sha256-lib"`.

Integration role: unlike SEC/ZIP, this driver is self-contained and platform-based. It registers algorithms directly on probe and processes queued `digest` requests through hardware.

Risks: only the `digest` path actually uses hardware; `init/update/final/...` all delegate to fallback state, so this is not a full hardware streaming hash implementation. DMA handling is complicated by the hardware’s lack of per-word valid-byte masking, requiring page-boundary alignment repair in `img_hash_dma_task()`. Tasklet/IRQ ordering and `hdev->flags` state transitions are the main concurrency surface.

Study notes: read `img_hash_digest()` and `img_hash_handle_queue()` first. Then study `img_hash_write_via_dma()` plus `img_hash_dma_task()` for the most hardware-specific logic. The fallback wiring in `img_hash_cra_init()` explains why streaming ops bypass hardware.
