# Research: sources/bpf-next/drivers/thermal/intel/thermal_interrupt.h

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/thermal_interrupt.h`
Common header for x86 thermal interrupt integration, exporting callback hooks, HWP notification, and `thermal_clear_package_intr_status()`. It is purely an interface surface used by `therm_throt.c`, `intel_hfi.c`, and package-threshold drivers; study it as the shared contract rather than as an implementation unit.
