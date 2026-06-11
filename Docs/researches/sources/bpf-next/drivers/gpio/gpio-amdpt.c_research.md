# Research: sources/bpf-next/drivers/gpio/gpio-amdpt.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-amdpt.c`
- Purpose: ACPI/platform driver for AMD Promontory GPIO, implemented as a thin wrapper around `gpio_generic_chip`.
- Important symbols/config: MMIO registers are direction/input/output plus sync/clockrate; `request`/`free` manage ownership bits in `PT_SYNC_REG`; ACPI IDs choose line count via match data (`PT_TOTAL_GPIO` or `PT_TOTAL_GPIO_EX`).
- Dependencies/integration/risk/study notes: requires an ACPI companion and platform MMIO resource, no DT path is present; initialization clears sync and clockrate registers after registration; there is no IRQ support in the visible file.
