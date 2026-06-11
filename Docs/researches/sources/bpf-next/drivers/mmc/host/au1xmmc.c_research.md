# Research: sources/bpf-next/drivers/mmc/host/au1xmmc.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/au1xmmc.c`
- Purpose: MMC/SD/SDIO host driver for Alchemy AU1xxx SoCs, with optional Au1xxx descriptor-based DMA and PIO fallback.
- Important symbols/config: `struct au1xmmc_host` tracks current request, DMA/PIO cursors, controller state (`HOST_S_*`), and mode flags (`HOST_F_*`). Register accessor macros like `HOST_STATUS()`/`HOST_CMD()` encode the MMIO layout.
- Dependencies: Alchemy-specific headers (`au1000.h`, `au1xxx_dbdma.h`, `au1100_mmc.h`), MMC core, platform-provided callbacks in `struct au1xmmc_platform_data`, clock API, workqueues, and optional LED trigger integration.
- Integration role: `au1xmmc_probe()` allocates an `mmc_host`, maps MMIO, requests IRQ, enables the peripheral clock, optionally configures board card-detect and dbdma, resets hardware, then calls `mmc_add_host()`. Requests run synchronously through `au1xmmc_request()` and complete later via IRQ plus BH work items.
- Data path behavior: `au1xmmc_prepare_data()` maps SG and either queues DBDMA descriptors or initializes PIO cursors. Command completion starts DMA or PIO transfer; data completion unmaps SG, inspects CRC/status bits, and derives `bytes_xfered` from DMA byte counters or remaining PIO length.
- Risks/study notes: DMA direction is set to `DMA_BIDIRECTIONAL` in visible code, which is unusual and worth verifying against platform DMA requirements. Card-detect intentionally avoids the controller’s native SD detect due to hardware wiring constraints documented in the header comment. Legacy resource handling is manual (`request_mem_region`, `ioremap`, `kfree(host->ioarea)`), so lifetime/error paths deserve scrutiny.
