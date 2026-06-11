# Research: sources/bpf-next/drivers/mmc/host/via-sdmmc.c

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/mmc/host/via-sdmmc.c`
- Purpose: PCI MMC/SD host driver for VIA `0x9530` card readers. It binds the PCI function to Linux `mmc_host`, drives MMIO SD/DMA/PCI-control blocks, and handles request execution, card detection, suspend/resume, and teardown.
- Important symbols/configuration: the register map is split across `VIA_CRDR_SDC_OFF`, `VIA_CRDR_DDMA_OFF`, and `VIA_CRDR_PCICTRL_OFF`; `struct via_crdr_mmc_host` holds active `mrq/cmd/data`, work items, timer, lock, power state, and quirks; `VIA_CRDR_QUIRK_300MS_PWRDELAY` lengthens power stabilization for a Lenovo subsystem ID.
- Request/data path: `via_sdc_request()` clears pending status, rejects missing-card requests, and starts `via_sdc_send_command()`. Data requests are always DMA-backed via `dma_map_sg()` plus `via_set_ddma()`, with `mmc->max_segs = 1` enforcing the hardware limitation. Completion is split across interrupt handlers, a timeout timer, and `finish_bh_work`.
- MMC integration: `via_sdc_ops` exposes `.request`, `.set_ios`, and `.get_ro`; `via_init_mmc_host()` advertises 4-bit SD high-speed support, 375 kHz to 48 MHz clocks, block-size/count limits, and single-segment request constraints. `probe()` powers/reset-initializes the controller, enables IRQs/timeouts, and registers the host.
- Dependencies/integration role: depends on PCI, Linux DMA mapping, workqueues, timers, and the MMC core. PM hooks save/restore SDHC and PCI-control register snapshots across suspend/resume.
- Risks/study notes: the code is hardware-quirk heavy. `via_set_ddma()` forcibly bumps the card clock from 375 kHz to 8 MHz for DMA, so low-speed behavior is intentionally distorted. Several paths use `BUG_ON()`/`WARN_ON()` on SG count and state assumptions. `via_reset_pcictrl()` uses `gatt &= VIA_CRDR_PCICLKGATT_3V3` in the 1.8 V path, which looks suspicious because it also clears unrelated bits from the temporary value. Response assembly in `via_sdc_get_response()` is worth tracing carefully because the controller stores bytes in a non-MMC-native order.
