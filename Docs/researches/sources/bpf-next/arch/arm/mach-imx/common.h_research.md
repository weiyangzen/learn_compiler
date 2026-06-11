# Research: sources/bpf-next/arch/arm/mach-imx/common.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/common.h`
- Purpose: central declaration header for the i.MX mach layer.
- Important symbols: CPU/restart/revision APIs, AIPS/GPC/ANATOP/SRC helpers, cpuidle power-mode enums, suspend entry points, cpufreq/l2cache hooks, and exported `smp_operations`.
- Dependencies/integration/risk: core ABI across many files; reading this header is the fastest way to map subsystem boundaries in the directory.
