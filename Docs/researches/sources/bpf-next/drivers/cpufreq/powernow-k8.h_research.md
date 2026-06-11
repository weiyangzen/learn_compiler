# Research: sources/bpf-next/drivers/cpufreq/powernow-k8.h

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernow-k8.h`
- Purpose: shared definitions for K8 PowerNow state, register constants, PST/PSB structures, and ACPI control-field masks. `struct powernow_k8_data` is the main runtime contract between init/target/get paths in `powernow-k8.c`.
- Important symbols: MSR constants (`MSR_FIDVID_CTL`, `MSR_FIDVID_STATUS`), FID/VID validity masks, low/high FID table boundaries, transition timing units (`STOP_GRANT_5NS`, `PLL_LOCK_CONVERSION`, `VST_UNITS_20US`), and `_PSS` bitfield masks/shifts.
- Study notes: this header encodes most of the hardware model and transition constraints; understanding it first makes the phase-based transition code in `powernow-k8.c` much easier to follow.
