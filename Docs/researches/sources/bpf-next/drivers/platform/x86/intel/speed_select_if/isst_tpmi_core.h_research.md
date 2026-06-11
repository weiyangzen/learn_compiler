# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.h

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.h`
Internal lifecycle header for the TPMI SST core, exposing init/exit and per-auxdev add/remove/suspend/resume entry points. It is simple glue, but its existence marks the split between the auxiliary probe wrapper and the reusable TPMI SST implementation.
