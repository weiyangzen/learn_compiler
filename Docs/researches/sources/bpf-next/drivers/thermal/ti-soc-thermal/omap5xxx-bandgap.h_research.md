# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5xxx-bandgap.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5xxx-bandgap.h`
- Purpose: OMAP5430 register map and threshold constants.
- Important symbols: per-domain offsets for GPU/MPU/CORE; shared control/status offsets; masks for freeze, hot/cold alert bits, TSHUT thresholds, history-buffer access; ADC bounds `540..945`; per-domain frequency/threshold constants.
- Dependencies: standard bit macros and consumption by `omap5-thermal-data.c`.
- Integration role: immutable hardware description feeding data tables and the generic register RMW helpers.
- Risks: comment typo labels the CORE block as “MPU register offsets”; harmless for build but easy to misread during maintenance.
- Study notes: values are structurally very close to DRA752, which explains why both later use similar feature sets and conversion tables.
