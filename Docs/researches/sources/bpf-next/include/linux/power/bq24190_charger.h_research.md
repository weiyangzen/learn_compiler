# Research: sources/bpf-next/include/linux/power/bq24190_charger.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/bq24190_charger.h`
Tiny platform-data header for TI bq24190, only carrying optional `regulator_init_data`. It depends on regulator machine data. Integration is straightforward charger-regulator registration; study note is that this is board-data-era configuration, not a rich runtime ABI.
