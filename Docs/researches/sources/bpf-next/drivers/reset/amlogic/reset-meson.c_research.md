# Research: sources/bpf-next/drivers/reset/amlogic/reset-meson.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/reset-meson.c`
Purpose: Primary MMIO-backed reset controller for several Meson SoC families.

Important symbols/configuration: Per-SoC `meson_reset_param` tables define reset count and register layout (`meson8b_param`, `meson_a1_param`, `meson_s4_param`, `t7_param`); `meson_reset_dt_ids[]` ties compatibles to those layouts; `regmap_config` is fixed 32-bit/4-byte stride MMIO.

Dependencies/integration: Platform driver maps one MMIO resource, wraps it in regmap, and reuses `meson_reset_controller_register()` from the common layer.

Risks/study notes: All family variation is declarative, which keeps probe simple but means any layout mismatch in DT compatible data propagates directly into wrong register accesses.
