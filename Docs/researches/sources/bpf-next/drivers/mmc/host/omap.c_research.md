# Research: sources/bpf-next/drivers/mmc/host/omap.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/omap.c`
- Purpose: legacy OMAP MMC host driver supporting multi-slot controllers, DMA/PIO transfer, cover-switch logic, and older OMAP1/OMAP2 register layouts.
- Important symbols/configuration: `struct mmc_omap_host` is the shared controller object; `struct mmc_omap_slot` models per-slot power, cover, queued request, and GPIO/platform hooks. Many register macros depend on `reg_shift`; feature bits distinguish OMAP generations.
- Data/command path: `mmc_omap_request()` arbitrates controller ownership per slot, `mmc_omap_prepare_data()` chooses DMA or SG-miter PIO, `mmc_omap_start_command()` programs response/data mode, and IRQ path `mmc_omap_irq()` handles FIFO service, protocol errors, end-of-command, and end-of-data. STOP/abort sequences are delegated to work items.
- Dependencies/integration: MMC core, DMAEngine, per-slot platform data (`omap_mmc_platform_data`), optional GPIOs for power/cover/switch, clocks `ick`/`fck`, custom workqueue, and sysfs attributes for slot metadata.
- Risks: concurrency is complex across slot arbitration, IRQ, DMA callback, timers, and workqueue. Abort handling disables IRQ and performs recovery asynchronously. DMA and end-of-data completion are synchronized via `brs_received`/`dma_done` flags. The driver expects platform data and refuses pure DT usage beyond a minimal OF match.
- Study notes: the distinctive part is multi-slot sharing of one controller. Track `mmc_omap_select_slot()`/`mmc_omap_release_slot()` first, then study DMA-vs-PIO flow and cover-switch polling behavior.
