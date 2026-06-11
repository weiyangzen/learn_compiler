# Research: sources/bpf-next/drivers/scsi/jazz_esp.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/jazz_esp.c`
- Purpose: platform front-end connecting the generic ESP SCSI core to MIPS JAZZ hardware and its VDMA engine.
- Important symbols: register accessors `jazz_esp_write8()` / `read8()`, DMA hooks `jazz_esp_send_dma_cmd()` / `dma_error()`, ops table `jazz_esp_ops`, and platform lifecycle `esp_jazz_probe()` / `esp_jazz_remove()`.
- Dependencies: JAZZ-specific DMA helpers (`vdma_*`), platform resources/IRQs, coherent DMA allocation for `command_block`, and the generic ESP layer via `esp_scsi.h`, `scsi_esp_register()`, and `scsi_esp_intr`.
- Integration role: fills `struct esp_driver_ops` so the shared ESP core can drive this machine’s MMIO and DMA model; probe wires resources, IRQ, SCSI ID, clock frequency, and registers the host.
- Risks: MMIO resources are used via raw `res->start` casts without `ioremap`; DMA register pointer is also a raw cast; error handling is mostly linear but depends on generic ESP cleanup being safe after partial init.
- Study notes: DMA direction is inverted at the VDMA layer (`write` selects `DMA_MODE_READ`); `jazz_esp_dma_drain()` is intentionally empty.
