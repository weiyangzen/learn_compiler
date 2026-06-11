# Research: sources/bpf-next/include/linux/mfd/rohm-generic.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-generic.h`
Shared ROHM PMIC support header with chip-type IDs, a generic `{device, regmap}` wrapper, DVS level bit definitions, and `struct rohm_dvs_config` describing per-power-state voltage/on masks. The exported helpers gate on `CONFIG_REGULATOR_ROHM`, so callers must handle build-time absence. This is the cross-chip contract tying DT-provided regulator state data to concrete register programming; risk is that wrong `level_map` or mask wiring can misprogram suspend/idle/run voltages across multiple PMIC families.
