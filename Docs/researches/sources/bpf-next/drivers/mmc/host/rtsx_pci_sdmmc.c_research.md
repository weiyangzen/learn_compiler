# Research: sources/bpf-next/drivers/mmc/host/rtsx_pci_sdmmc.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/rtsx_pci_sdmmc.c`
- Purpose: Realtek PCIe SD/MMC host driver implementing `mmc_host_ops` on top of the `rtsx_pci` register/DMA command engine, including SD Express handoff for newer chips.
- Important symbols/configuration: `struct realtek_pci_sdmmc` holds PCI controller state, current `mrq`, DMA cookie bookkeeping, clock/timing flags, and eject state. Core request path is `sdmmc_request()` -> workqueue `sd_request()` -> command/data helpers such as `sd_send_cmd_get_rsp()`, `sd_rw_multi()`, `sd_normal_rw()`. Tuning is handled by `sd_tuning_rx*()` and `sd_change_phase()`. Power/IOS transitions live in `sdmmc_set_ios()`, `sd_power_on/off()`, `sd_set_timing()`, `sdmmc_switch_voltage()`.
- Dependencies: Linux MMC core APIs, PCI/platform infrastructure, PM runtime, and many `rtsx_pci_*` helpers for batched register writes, DMA mapping, ping-pong/ring buffer access, and card power control.
- Integration role: Bridges MMC core requests to Realtek PCI command sequences. Probe wires into an existing `rtsx_pcr` via `platform_data`, registers card-event callback, and publishes capabilities from `pcr->extra_caps`. Removal completes unfinished transfers safely.
- Risks: Heavy controller-specific sequencing with many magic register values; correctness depends on `pcr_mutex`/`host_mutex` ordering and DMA cookie consistency. `sdmmc_request()` dereferences `mrq->data` via `sdio_extblock_cmd(mrq->cmd, data)` without guarding `data`, so safety relies on short-circuit evaluation by `sd_rw_cmd()`. SD Express mode forcibly sets `host->eject`, effectively abandoning legacy SD mode for that insertion.
- Study notes: Compare PCI and USB Realtek drivers for shared protocol patterns versus transport differences. The tuning flow chooses the midpoint of the longest passing phase window; that logic is central for UHS reliability. `init_extra_caps()` and `realtek_init_host()` are the main capability surface.
