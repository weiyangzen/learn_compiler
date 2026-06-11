# Research: sources/bpf-next/drivers/crypto/omap-des.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/omap-des.c`
- Purpose: complete OMAP DES/3DES platform driver with crypto-engine integration, DMA/PIO data path, runtime PM, and algorithm registration.
- Important symbols/configuration: register macros for key/IV/control/DMA/IRQ, mode flags `FLAGS_ENCRYPT/CBC/INIT/BUSY`, `omap_des_pdata` tables for OMAP4 offsets, and four registered skcipher algorithms (`ecb/cbc` for DES and 3DES).
- Main flow: request enters via `omap_des_crypt()`, is queued to crypto engine, prepared by `omap_des_prepare_req()` using `omap_crypto_align_sg()`, hardware configured in `omap_des_write_ctrl()`, then processed via DMA (`omap_des_crypt_dma_start`) or IRQ-driven PIO fallback.
- Dependencies: crypto engine/skcipher API, DMAengine, platform/of probing, PM runtime, shared OMAP SG helper.
- Integration role: hardware-backed skcipher provider for OMAP DES blocks; SoC-specific behavior is isolated through `omap_des_pdata` and DT match data.
- Risks/study notes: probe falls back to PIO only if DMA setup fails and IRQ registers are defined; done path calls `dma_sync_sg_for_device()` on output before unmap, which is unusual enough to scrutinize; `BUG_ON()` in IRQ path turns malformed SG state into fatal kernel failure.
