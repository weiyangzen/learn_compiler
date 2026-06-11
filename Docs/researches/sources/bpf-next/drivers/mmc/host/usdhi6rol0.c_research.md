# Research: sources/bpf-next/drivers/mmc/host/usdhi6rol0.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/usdhi6rol0.c`
- Purpose: Renesas USDHI6ROL0 SD/SDIO host driver with its own request state machine, per-page PIO mapping/bounce logic, optional DMA via separate RX/TX DMA channels, SDIO IRQ support, and fixed timeout recovery.
- Important symbols/config: `struct usdhi6_host`, `enum usdhi6_wait_for`, state handlers `usdhi6_end_cmd()/usdhi6_read_block()/usdhi6_mwrite_block()` and IRQ pair `usdhi6_sd()`/`usdhi6_sd_bh()`; DMA setup is gated by `USDHI6_MIN_DMA=64`; fixed request timeout is `USDHI6_REQ_TIMEOUT_MS=4000`.
- Dependencies/integration: uses MMC core, regulators, DT parsing, pinctrl voltage-state switching, DMAEngine, and three named IRQs (`card detect`, `data`, `SDIO`); unlike TMIO-based drivers it owns the full sequencing logic itself.
- Risks/study notes: SG/page handling is the most delicate part of the file, especially cross-page blocks via `bounce_buf`; multi-block support is intentionally narrow (MMC multi-block requires `512`-byte blocks, SDIO extended multi-block only selected sizes); timeout handling is fixed-duration and explicitly compensates for possible DMA/PIO deadlocks rather than card-specific `busy_timeout`.
