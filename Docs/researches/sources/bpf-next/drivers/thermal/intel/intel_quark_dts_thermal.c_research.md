# Research: sources/bpf-next/drivers/thermal/intel/intel_quark_dts_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_quark_dts_thermal.c`
Quark DTS thermal driver built on IOSF MBI, exposing one thermal zone with critical/hot trips and optional trip reprogramming if the DTS lock bit allows it. Core pieces are `soc_sensor_entry`, IOSF register helpers like `soc_dts_enable()/disable()`, `get_trip_temp()/update_trip_temp()`, and the `quark_dts` zone registration; the main study note is units, because the code appears to manipulate temperatures in plain degrees while the thermal core usually expects millidegrees.
