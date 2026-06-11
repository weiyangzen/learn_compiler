# Research: sources/bpf-next/drivers/gpio/gpio-amd-fch.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-amd-fch.c`
- Purpose: platform GPIO driver for AMD G-series FCH GPIO MMIO block, using board-specific platform data to map logical GPIOs onto register indices.
- Important symbols/config: hard-coded resource covers `AMD_FCH_MMIO_BASE + AMD_FCH_GPIO_BANK0_BASE`; direction/read/write are single-bit flags within per-GPIO 32-bit registers (`DIRECTION`, `WRITE`, `READ`); `amd_fch_gpio_pdata` supplies `gpio_reg[]`, names, and line count.
- Dependencies/integration/risk/study notes: this is platform-data driven rather than firmware-discovered, and there is no IRQ support; locking is a plain spinlock around relaxed MMIO operations; correctness depends heavily on external platform data because register layout is indirect.
