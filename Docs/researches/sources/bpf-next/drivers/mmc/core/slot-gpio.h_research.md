# Research: sources/bpf-next/drivers/mmc/core/slot-gpio.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/slot-gpio.h`
Purpose: minimal internal declaration for slot-GPIO helper allocation. Important symbols: `mmc_gpio_alloc()`. Dependencies: forward declaration of `struct mmc_host`. Integration role: included by MMC core pieces needing the helper setup entry point. Risks: only allocation is declared here; the fuller public API likely lives elsewhere, so this header is intentionally narrow. Study notes: the file is a private core header, not the user-facing `<linux/mmc/slot-gpio.h>`.
