# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/hsw_ext_idle.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/hsw_ext_idle.c`
Intel Haswell-extended package idle monitor for `PC8/PC9/PC10`. It reads specific residency MSRs and divides deltas by TSC delta to compute percentages. Dependencies are x86 MSR access, Intel vendor/family/model detection, and the shared monitor ABI. Integration role is a specialized plugin activated only for family 6 model `0x45`. Risks: extremely model-specific, so coverage is intentionally narrow; validity is tracked per CPU but any MSR read failure drops output to error markers.
