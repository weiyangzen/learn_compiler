# Research: sources/bpf-next/drivers/platform/x86/intel/telemetry/Makefile

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/Makefile`
Build definition for the legacy telemetry stack, splitting code into `core`, `pltdrv`, and `debugfs` modules under one `CONFIG_INTEL_TELEMETRY` umbrella. Integration is conventional and highlights the architecture: generic exported API, platform backend, and debugfs presentation.
