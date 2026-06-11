# Research: sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.h

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.h`
Internal header defining `struct uncore_data`, uncore agent bit masks, supported attribute indices, and frontend/backend lifecycle APIs. It is the structural ABI for all uncore frequency backends; the main maintenance risk is manual size/synchronization, especially `uncore_attrs[15]` and the large embedded attribute set that must stay consistent with `uncore-frequency-common.c`.
