# Research: sources/bpf-next/drivers/mmc/core/slot-gpio.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/slot-gpio.c`
Purpose: generic GPIO-backed card-detect and write-protect helper for MMC hosts, including debounce and IRQ-to-rescan wiring. Important symbols: `mmc_gpio_alloc()`, `mmc_gpio_get_ro()`, `mmc_gpio_get_cd()`, `mmc_gpiod_request_cd[_irq]()`, `mmc_gpio_set_cd_wake()`, `mmc_gpiod_request_ro()`, `mmc_host_can_gpio_{cd,ro}()`, internal `struct mmc_gpio`. Dependencies: gpiod consumer API, IRQ helpers, host slot state, and delayed rescan via `mmc_detect_change()`. Integration role: support library for host drivers, abstracting GPIO polarity/debounce/wakeup details away from controller-specific code. Risks: debounce falls back to software delay if hardware debounce setup fails; CD polarity may be toggled twice depending on `override_active_level` and `MMC_CAP2_CD_ACTIVE_HIGH`; failed IRQ setup forces polling mode. Study notes: `host->slot.handler_priv` owns the helper context and must be allocated before the request helpers run.
