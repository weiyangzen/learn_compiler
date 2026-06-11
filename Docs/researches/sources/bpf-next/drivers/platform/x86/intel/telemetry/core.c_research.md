# Research: sources/bpf-next/drivers/platform/x86/intel/telemetry/core.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/core.c`
Generic API layer for the legacy SoC telemetry subsystem, exporting event-log and trace-verbosity helpers and storing the active platform backend in `telm_core_conf`. Important symbols are `struct telemetry_core_config`, `telemetry_set_pltdata()`, `telemetry_get_evtname()`, and the default no-op ops table; integration role is inter-module glue used by `pltdrv.c` and `debugfs.c`. Risks/study notes: default ops silently return zero/success-like values, so consumers rely on proper platform registration to get meaningful behavior.
