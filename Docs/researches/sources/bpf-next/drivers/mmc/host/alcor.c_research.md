# Research: sources/bpf-next/drivers/mmc/host/alcor.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/alcor.c`
- Purpose: platform-side MMC host driver for Alcor AU6601/AU6621 controllers behind `alcor_pci`; implements request submission, power/clock/bus setup, IRQ handling, and mixed DMA/PIO data paths for SD/MMC cards.
- Important symbols/config: `struct alcor_sdmmc_host` is the full runtime state; `alcor_pll_cfg[]` defines selectable PLL sources/dividers; `COOKIE_*` in `mmc_data->host_cookie` tracks DMA mapping state; `alcor_sdc_ops` wires the driver into the MMC core.
- Dependencies: relies on `linux/alcor_pci.h` MMIO helpers/register definitions, MMC core (`mmc_request`, `mmc_host_ops`), scatterlist iteration, DMA mapping, delayed work for watchdog timeouts, and platform device plumbing.
- Integration role: `alcor_pci_sdmmc_drv_probe()` allocates an `mmc_host`, requests a threaded IRQ, initializes hardware/MMC limits, then registers the host. Request flow is `pre_req` DMA eligibility check -> `request` -> command IRQ/data IRQ progression -> optional CMD12 -> `mmc_request_done`.
- Data path behavior: DMA is only attempted for aligned multi-block CMD18/CMD25 transfers with page-sized SG entries; otherwise PIO uses `sg_mapping_iter` one block at a time. IRQ fast-path tries to complete simple command/data events in hardirq before falling back to threaded handling.
- Risks/study notes: file explicitly states it was reverse-engineered without documentation; power-up and HW init sequences are “mimic original driver” logic and timing-sensitive. `alcor_data_set_dma()` truncates DMA address to `u32`, so visible code assumes 32-bit DMA addressing. Several comments note uncertain register semantics and controller quirks.
