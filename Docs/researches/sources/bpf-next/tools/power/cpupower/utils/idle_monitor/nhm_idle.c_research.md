# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/nhm_idle.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/nhm_idle.c`
Implements an Intel Nehalem-style monitor for core/package `C3/C6` residency. It snapshots four MSRs plus TSC, then renders percentages from delta ratios. Dependencies are invariant TSC + APERF capability checks and generic monitor infrastructure. Integration role is one of the legacy Intel package/core C-state plugins. Risks: registration is broad for Intel systems with needed caps, but the model gating is much looser than in later plugins, so feature availability is assumed from MSR access success.
