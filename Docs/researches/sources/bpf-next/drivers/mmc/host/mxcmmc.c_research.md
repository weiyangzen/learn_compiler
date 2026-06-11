# Research: sources/bpf-next/drivers/mmc/host/mxcmmc.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/mxcmmc.c`
- Purpose: Freescale i.MX21/i.MX31/MPC512x SDHC host driver implementing MMC core `mmc_host_ops` for request submission, bus/power setup, RO/CD handling, and optional SDIO IRQ support.
- Important symbols/configuration: `struct mxcmci_host` holds request state, DMA channel/descriptor, clocks, watchdog, SoC type, and platform-data hooks. Register/bitfield macros describe controller ABI. `mxcmci_of_match` selects `IMX21_MMC`/`IMX31_MMC`/`MPC512X_MMC`. PPC builds use big-endian MMIO helpers and buffer byte swapping.
- Data/command path: `mxcmci_request()` sets up DMA or PIO, `mxcmci_start_cmd()` programs response mode and IRQ mask, `mxcmci_cmd_done()` transitions into data transfer or request completion, and `mxcmci_data_done()`/`mxcmci_datawork()` finish transfer and optionally send STOP. PIO uses `mxcmci_pull()`/`push()` plus busy polling; DMA uses `dmaengine_prep_slave_sg()` with a watchdog timeout.
- Dependencies/integration: MMC core, regulator helpers, DT parsing via `mmc_of_parse()`, optional platform callbacks from `imxmmc_platform_data`, generic DMAEngine or legacy i.MX DMA selection, two clocks (`ipg`, `per`), and card-detect via DAT3 IRQ or platform callback.
- Risks: mutable shared state (`req`, `cmd`, `data`) is touched from IRQ, workqueue, DMA callback, and watchdog paths; DMA falls back silently to PIO on alignment/size limits; watchdog forcibly nulls request state; `dma_map_sg()` is treated as requiring `nents == sg_len`; suspend/resume only toggles clocks and does not visibly restore controller registers.
- Study notes: focus on the DMA-vs-PIO split, the `use_sdio`/IRQ mask handling, the IMX31 SDIO 4-bit quirk in `mxcmci_init_card()`, and the big-endian MPC512x compatibility path.
