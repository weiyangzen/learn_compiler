# Research: sources/bpf-next/include/linux/power/bq2415x_charger.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/bq2415x_charger.h`
Platform-data header for TI bq2415x chargers. It defines charger modes (`bq2415x_mode`) and `bq2415x_platform_data` fields for current/voltage defaults, sense resistor, and an optional notification power-supply name. Integration role is old-style board data into the charger driver; main risk is that several fields use sentinel `-1` or invalid resistor values to disable configuration paths, so consumers must distinguish “unspecified” from real electrical values.
