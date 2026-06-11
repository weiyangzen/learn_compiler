# Research: sources/bpf-next/drivers/thermal/st/st_thermal_memmap.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/st_thermal_memmap.c`
- Purpose/integration: STi memory-mapped backend for the shared ST thermal core; sets up a MMIO regmap, allocates interrupt-specific fields, programs critical threshold IRQs, and delegates most lifecycle handling to `st_thermal_register()/unregister()`.
- Key points/risks/study: Important symbols are `st_mmap_thermal_regfields`, `st_mmap_sensor_ops`, `st_407_cdata`, and the IRQ handler that simply notifies the thermal zone. Risks: only one compatible (`st,stih407-thermal`) is present, critical trip is hardcoded from compat data rather than DT, and IRQ re-enable semantics depend on core resume plus backend `enable_irq()`.
