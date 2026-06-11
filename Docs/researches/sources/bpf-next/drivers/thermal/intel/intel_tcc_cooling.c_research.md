# Research: sources/bpf-next/drivers/thermal/intel/intel_tcc_cooling.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_tcc_cooling.c`
Wraps the TCC offset library as a thermal cooling device named `"TCC Offset"` for supported Intel CPUs with a programmable, unlocked TCC offset. Integration is straightforward through `thermal_cooling_device_register()` and the `intel_tcc_*` APIs, with CPU gating via `tcc_ids[]`; study the narrow allowlist and the assumption that a single global cooling device is sufficient for the machine.
