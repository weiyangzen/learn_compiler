# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/pmu.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/pmu.h`
Message/command ABI for PMU firmware, especially ACR bootstrap flows. It defines `nv_pmu_args`, init message layout, and command/message structs for WPR init and single/multi-falcon bootstrap. Integration role: host-driver to PMU microcode protocol; risk is exact binary layout sensitivity and undocumented fields like `pad`/`reserved`.
