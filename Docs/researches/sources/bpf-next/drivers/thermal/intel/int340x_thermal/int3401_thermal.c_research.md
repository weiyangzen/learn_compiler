# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3401_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3401_thermal.c`
- Purpose: thin ACPI platform wrapper that instantiates the generic processor thermal device stack for `INT3401`.
- Key symbols: `int3401_add()` allocates `struct proc_thermal_device` and delegates to `proc_thermal_add()`; suspend/resume just forward to processor-thermal helpers.
- Dependencies/integration: ACPI match table, platform driver, shared processor thermal core in `processor_thermal_device.c`.
- Risks/study notes: almost all behavior lives in shared helpers; this file mainly wires lifecycle and PM.
