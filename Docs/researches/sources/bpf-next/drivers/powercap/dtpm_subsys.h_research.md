# Research: sources/bpf-next/drivers/powercap/dtpm_subsys.h

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/dtpm_subsys.h`
- Purpose/integration: tiny header declaring DTPM backend ops and constructing the compile-time `dtpm_subsys[]` list from `CONFIG_DTPM_CPU` and `CONFIG_DTPM_DEVFREQ`.
- Key points/risks: the array definition lives in the header, so it relies on being included in a single translation unit (`dtpm.c`) to avoid multiple-definition issues. It is the dispatch table used for hierarchy setup plus optional init/exit hooks.
