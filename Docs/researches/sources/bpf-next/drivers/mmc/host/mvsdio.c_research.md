# Research: sources/bpf-next/drivers/mmc/host/mvsdio.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mvsdio.c`
- Purpose: Marvell MMC/SD/SDIO platform driver with mixed DMA/PIO data paths, auto-CMD12 support, SDIO IRQ signaling, software timeout recovery, and MBUS window programming for DMA reachability.
- Important symbols/configuration: module params `maxfreq` and `nodma`; `struct mvsd_host` caches transfer mode, interrupt enables, current request, clock/timing data, and PIO/DMA state. Request timeout is enforced with a `timer_list`.
- Core flow: `mvsd_request()` builds command and transfer-mode words, calls `mvsd_setup_data()` to choose DMA or PIO, enables the appropriate interrupt set, and arms the timeout timer. `mvsd_irq()` services PIO FIFOs inline, then finalizes command/data with `mvsd_finish_cmd()` / `mvsd_finish_data()` when completion/error bits arrive.
- DMA/PIO selection: DMA is disabled if forced by module param or if block size / SG offset alignment is unsafe; host-to-card DMA also rejects buffers not 64-byte aligned. PIO code manually handles sub-word tail bytes for odd transfer sizes.
- Dependencies: MMC core, platform resources/clock, DMA mapping APIs, MBUS DRAM window info from `mv_mbus_dram_info()`, GPIO-based read-only/card detect via MMC helpers, and register definitions from `mvsdio.h`.
- Integration role: unlike MMCI/MediaTek, this driver is self-contained and uses only one SG segment (`mmc->max_segs = 1`). It enables SDIO IRQ via controller interrupt bits rather than threaded MMC IRQ helpers.
- Risks: lots of hardware-specific workarounds, especially the FIFO-empty pre-transfer wait and unreliable FIFO threshold bits in PIO mode. Timeout recovery forcibly resets the controller and then reconstructs partial completion state, so reading error paths is important.
- Study notes: inspect `mvsd_setup_data()` and the PIO branch inside `mvsd_irq()` together; the driver’s real complexity is in those transfer-path quirks, not in probe/remove.
