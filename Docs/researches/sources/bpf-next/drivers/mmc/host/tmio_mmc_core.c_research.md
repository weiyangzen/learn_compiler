# Research: sources/bpf-next/drivers/mmc/host/tmio_mmc_core.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/tmio_mmc_core.c`
- Purpose: generic TMIO MMC core implementing request lifecycle, PIO data movement, DMA handoff hooks, IRQ handling, card detect/SDIO IRQ, power/clock transitions, timeout recovery, and host probe/remove/runtime PM.
- Important symbols/config: exported entry points `tmio_mmc_host_alloc/probe/remove`, `tmio_mmc_irq`, runtime PM helpers, request engine `tmio_process_mrq()`, command/data handlers `tmio_mmc_cmd_irq()` / `tmio_mmc_data_irq()`, and timeout fallback `tmio_mmc_reset_work()`.
- Dependencies/integration: consumes `tmio_mmc_host` callbacks from the header and platform `tmio_mmc_data`; visible integration point is `uniphier-sd.c`, which supplies clocks, DMA ops, and host-specific flags while reusing this core wholesale.
- Risks/study notes: concurrency is intricate, using `host->mrq = ERR_PTR(...)` sentinels to serialize `.set_ios()`, timeout reset work, and request submission; auto-CMD12 support is limited and nonstandard stop commands are only warned about; response reconstruction is controller-specific and intentionally rewrites short vs 136-bit response ordering.
