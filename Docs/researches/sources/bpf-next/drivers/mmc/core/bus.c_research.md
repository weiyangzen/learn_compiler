# Research: sources/bpf-next/drivers/mmc/core/bus.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/bus.c`
- Purpose: implements the MMC bus type, card device model plumbing, uevents, driver registration, and card add/remove lifecycle.
- Important symbols: `mmc_bus_type`, `mmc_register_driver()`, `mmc_alloc_card()`, `mmc_add_card()`, and `mmc_remove_card()`; sysfs attribute `type`; uevent builder adds `MMC_TYPE`, `MMC_NAME`, `SDIO_*`, and `MODALIAS=mmc:block`.
- Dependencies/config: depends on device core, runtime PM, OF, SDIO CIS helpers, and host bus ops.
- Integration role: this file is the glue between detected cards and per-card drivers like `mmcblk`; it also manages card debugfs setup and undervoltage notifier registration for supported eMMC cards.
- Risks/study notes: add/remove paths span device-core state, debugfs, OF child-node association, and CQE disable; tracing `mmc_add_card()` and `mmc_remove_card()` clarifies how the card object becomes a driver-model device.
