# Research: sources/bpf-next/include/linux/mmc/pm.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/pm.h`
- Purpose: shared MMC/SDIO suspend/resume power-management flag definitions across host/core/function-driver layers.
- Important symbols/config:
  - `mmc_pm_flag_t` typedef.
  - `MMC_PM_KEEP_POWER` and `MMC_PM_WAKE_SDIO_IRQ`.
- Dependencies/integration:
  - Included by host and SDIO function APIs so PM capability requests can flow across subsystem layers.
- Risks:
  - Small file, but flags are cross-layer contract bits; mismatched interpretation affects suspend behavior.
- Study notes:
  - This is pure shared vocabulary, not logic.
