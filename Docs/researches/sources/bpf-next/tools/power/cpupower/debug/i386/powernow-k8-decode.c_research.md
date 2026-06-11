# Research: sources/bpf-next/tools/power/cpupower/debug/i386/powernow-k8-decode.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/i386/powernow-k8-decode.c`
Purpose: decode AMD K8 PowerNow FID/VID from live MSR `0xc0010042`.

Important symbols/configuration: `get_fidvid()` reads `MSR_FIDVID_STATUS`; helpers map FID to MHz and VID to mV; `main()` defaults to CPU 0 or accepts a CPU number.

Dependencies: MSR device access and root privileges.

Integration role: counterpart to `centrino-decode` for older AMD systems.

Risks/study notes: limited to 32 CPUs; conversion formulas are hardware-specific and not general across families.
