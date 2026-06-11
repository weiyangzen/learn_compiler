# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/base.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/base.c`
- Purpose: generic GPIO API, DCB lookup, event delivery, init-time reset, and optional power-cable checks.
- Important symbols: `nvkm_gpio_find/set/get/reset`; interrupt event glue `nvkm_gpio_intr_*`; `nvkm_gpio_init()` optionally checks `NvPowerChecks` against DCB tags like `DCB_GPIO_POWER_ALERT`; DMI quirk table resets Apple systems specially.
- Dependencies/integration: depends on BIOS DCB GPIO tables, `nvkm_event`, `nvkm_boolopt`, and per-chip `nvkm_gpio_func` implementations; used by RAM code and likely display/power flows.
- Risks/study notes: behavior is firmware-table-driven and board-specific; power-check failures abort init; Apple quirk is hardcoded.
