# Research: sources/bpf-next/drivers/crypto/atmel-tdes.c

Source group: `group-001223-b194606069ed`
Grouped report: `Docs/researches/groups/group-001223-b194606069ed_research.md`

## `sources/bpf-next/drivers/crypto/atmel-tdes.c`
- Purpose: Linux kernel async `skcipher` driver for Atmel DES/3DES hardware, exposing `ecb(des)`, `cbc(des)`, `ecb(des3_ede)`, and `cbc(des3_ede)` through the crypto API.
- Important symbols: `struct atmel_tdes_dev` is the per-device execution state; `struct atmel_tdes_ctx` stores key material and selected device; `struct atmel_tdes_reqctx` stores mode bits and CBC decrypt trailing block state. `TDES_FLAGS_*` mixes hardware mode bits with software state (`INIT`, `FAST`, `BUSY`, `DMA`).
- Data path: requests are queued in `crypto_queue`, started by `atmel_tdes_handle_queue()`, programmed by `atmel_tdes_write_ctrl()`, then executed via either internal PDC (`atmel_tdes_crypt_pdc`) or external DMA engine (`atmel_tdes_crypt_dma`). Completion is interrupt/tasklet driven via `atmel_tdes_irq()` and `atmel_tdes_done_task()`.
- Dependencies: kernel clock/reset APIs, platform resources, scatterlist walking/copying, DMA mapping/engine APIs, crypto internal DES helpers (`verify_skcipher_des_key`, `verify_skcipher_des3_key`), and register definitions from `atmel-tdes-regs.h`.
- Integration role: binds as a platform driver on `atmel,at91sam9g46-tdes`, probes one hardware block, classifies capabilities from `hw_version`, allocates bounce buffers, optionally acquires `tx`/`rx` DMA channels, then registers the four skcipher algorithms.
- Risks: code assumes “one TDES IP per SoC” via `atmel_tdes_dev_alloc()` choosing the first global device; queueing/tasklet state is serialized around one active request only. Fast-path DMA depends on SG alignment and equal mapped lengths; fallback buffer path copies through a single page-sized staging buffer. Any descriptor or IV handling change needs care because CBC decrypt updates IV from saved last ciphertext.
- Study notes: version gating is coarse (`hw_version & 0xf00`), so unsupported revisions drop to minimum capability behavior. Watch the handoff between `FAST` SG DMA and buffer-copy mode; cleanup paths (`*_stop`, `finish_req`) are where correctness bugs would surface first.
