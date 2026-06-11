# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-bandgap.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-bandgap.h`
- Purpose: register map, bit definitions, ADC-table bounds, frequency limits, and threshold constants for DRA752 bandgap sensors.
- Important symbols: per-domain register offsets for `CORE`, `IVA`, `MPU`, `DSPEVE`, `GPU`; common control/status offsets; masks like `DRA752_BANDGAP_CTRL_1_FREEZE_*`; ADC bounds `540..945`; hot/cold thresholds mostly `800/795`.
- Dependencies: relies on standard kernel bit macros (`BIT`) and is consumed by DRA752 data tables.
- Integration role: hardware description layer used by `dra752-thermal-data.c` and ultimately by the generic `ti-bandgap` accessors.
- Risks: comments state it is auto-generated; any mismatch with silicon/TRM propagates into all sensor programming. Threshold and frequency constants are duplicated per domain, increasing maintenance surface.
- Study notes: base offsets are relative to `FUSE_OPP_BGAP_GPU`, so data code must use the correct base resource mapping.
