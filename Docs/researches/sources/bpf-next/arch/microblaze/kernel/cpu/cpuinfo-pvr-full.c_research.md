# Research: sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-pvr-full.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-pvr-full.c`
Populates `struct cpuinfo` from hardware PVR registers using `get_pvr()` and `PVR_*` extraction macros, while warning if PVR and DTS disagree. It integrates after static/DTS initialization to refine hardware truth; the fallback path for broken PVRs is explicit, and the main risk is overwriting DTS-derived expectations with register data that may be incomplete or buggy.
