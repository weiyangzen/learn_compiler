# Research: sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.h

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.h`
Header for the shared SoC DTS IOSF driver, defining sensor counts, interrupt type enum, and the `intel_soc_dts_sensors`/`intel_soc_dts_sensor_entry` data structures. Its integration role is to let front-end drivers like `intel_soc_dts_thermal.c` instantiate the common IOSF thermal logic; study it as the ABI between the interrupt front-end and the shared sensor backend.
