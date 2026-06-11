# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.h

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.h`
- Purpose: central ABI/header for the TI bandgap subsystem.
- Important symbols: descriptor structs `temp_sensor_registers`, `temp_sensor_data`, `temp_sensor_regval`, `ti_temp_sensor`, `ti_bandgap`, `ti_bandgap_data`; feature bits `TI_BANDGAP_FEATURE_*` and predicate macro `TI_BANDGAP_HAS`.
- Dependencies: kernel core types, PM headers, `gpio_desc` forward declaration; SoC-specific exported `*_data` symbols are conditionally declared by Kconfig.
- Integration role: contract between generic driver code, SoC data tables, and thermal glue.
- Risks: many fields are optional depending on features; users must respect `TI_BANDGAP_HAS()` before dereferencing/register programming. The flexible-array `sensors[]` means config objects must be defined with correct trailing initializers.
- Study notes: header comments are strong guidance for how the data model is intended to scale across SoC revisions.
