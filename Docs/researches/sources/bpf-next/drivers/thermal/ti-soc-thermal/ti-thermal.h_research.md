# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal.h`
- Purpose: small shared header for TI thermal constants and callback declarations.
- Important symbols: PCB gradient constants for OMAP4430/4460/4470/5430 and DRA752; trip-point constants `OMAP_TRIP_*`; `FAST_TEMP_MONITORING_RATE`; conditional prototypes/stubs for `ti_thermal_*` functions.
- Dependencies: includes `ti-bandgap.h`; compile-time behavior depends on `CONFIG_TI_THERMAL`.
- Integration role: lets low-level data tables reference thermal callbacks even when the thermal glue is disabled, via inline no-op stubs.
- Risks: DRA752 gradient constant naming implies a single shared calibration across all DRA752 domains; if domains differ, this abstraction is too coarse.
- Study notes: the stubbed-out callbacks mean `ti-bandgap.c` can still compile and probe without the generic thermal framework layer.
