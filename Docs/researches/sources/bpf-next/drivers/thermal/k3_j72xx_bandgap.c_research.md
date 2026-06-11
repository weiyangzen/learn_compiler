# Research: sources/bpf-next/drivers/thermal/k3_j72xx_bandgap.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/k3_j72xx_bandgap.c`
More advanced TI J72xx VTM driver with polynomial/efuse-derived temperature tables, optional errata i2128 workaround, per-sensor registration, and hardware TSHUT threshold programming. Important symbols are the table-build helpers (`init_table()`, `prep_lookup_table()`), `derived_table`, `get_efuse_values()`, `k3_j72xx_bandgap_init_hw()`, and PM hooks; dependencies include multiple MMIO regions, runtime PM, OF match data, and hwmon sysfs, with study points around the global `derived_table` shared across devices and the sensor-0-driven table initialization flow.
