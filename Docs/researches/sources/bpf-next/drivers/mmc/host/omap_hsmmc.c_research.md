# Research: sources/bpf-next/drivers/mmc/host/omap_hsmmc.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/omap_hsmmc.c`
- Purpose: OMAP2430+ high-speed MMC/SD/SDIO host driver with DMA, runtime PM, optional dual-voltage switching, SDIO wake IRQ support, and HS/DDR modes.
- Important symbols/configuration: `struct omap_hsmmc_host` stores request state, cached register context, DMA channels, regulators (`vmmc`, `vqmmc`, `pbias`), PM/wake bookkeeping, and platform-data/controller flags. DT matching injects `reg_offset` and controller quirks into `omap_hsmmc_platform_data`.
- Data/command path: `omap_hsmmc_request()` prepares DMA, optionally sends SBC, starts DMA, and programs CMD. IRQ handling is split between `omap_hsmmc_irq()` and `omap_hsmmc_do_irq()`, with explicit handling for AC12 errors, response-busy commands, and DMA completion races via `dma_ch`/`req_in_progress`.
- Dependencies/integration: MMC core pre/post request hooks, runtime PM, regulators, DMAEngine, pinctrl for wakeup muxing, DT properties such as `ti,dual-volt`/`ti,non-removable`, and debugfs register dump support.
- Risks: power, PM, and IRQ state interact tightly; SDIO wake handling depends on a second IRQ and pinctrl state correctness; DMA path assumes block-size alignment and 4-byte multiple transfers; context-restore logic compares raw register snapshots to detect loss. Error paths can terminate DMA and complete the request from either IRQ or DMA callback side.
- Study notes: key areas are the regulator/pbias sequencing, `AUTO_CMD23` support, runtime suspend/resume with pending SDIO IRQ detection, and the multiblock-read quirk installation for specific OMAP3 revisions.
