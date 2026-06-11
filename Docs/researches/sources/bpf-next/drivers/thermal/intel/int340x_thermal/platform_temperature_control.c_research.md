# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/platform_temperature_control.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/platform_temperature_control.c`
- Purpose: exposes Intel processor MMIO “Platform Temperature Control” registers through sysfs and debugfs for three hardware instances.
- Key symbols: `struct ptc_data`; `ptc_mmio_regs[]` describes bitfields/units; generated sysfs attrs `temperature_target`, `enable`, `thermal_tolerance`; debugfs `temperature_N` writes temperature override and enable bits.
- Dependencies/integration: requires processor thermal MMIO base from `struct proc_thermal_device`; uses global `ptc_instance[]`, a global mutex, and sysfs/debugfs creation from `proc_thermal_ptc_add()/remove()`.
- Risks/study notes: all instances are stored in static global state, so this is effectively singleton-oriented; attribute index lookup depends on string matching; debugfs write of `0` disables override, any nonzero value both writes override temp and enables it.
