# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/cpuid.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/cpuid.c`
Extracts vendor/family/model/stepping from `/proc/cpuinfo` and augments that with CPUID-derived capability bits. Key outputs are `CPUPOWER_CAP_*` flags such as invariant TSC, APERF, Intel perf-bias/turbo-ratio, AMD CPB/HW P-state/RDPRU, and `AMD_PSTATE` mode detection. Dependencies are `helpers/helpers.h`, `/proc/cpuinfo`, and x86 `<cpuid.h>` when available. Integration role is critical: many commands branch on `cpupower_cpu_info.vendor/family/caps`. Risks: parsing assumes `/proc/cpuinfo` formatting, only inspects `base_cpu`, and capability policy intentionally masks older AMD CPB/HW P-state flags when amd-pstate is active.
