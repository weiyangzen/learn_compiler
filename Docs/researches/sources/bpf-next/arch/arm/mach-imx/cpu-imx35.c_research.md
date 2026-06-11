# Research: sources/bpf-next/arch/arm/mach-imx/cpu-imx35.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx35.c`
- Purpose: i.MX35 revision detection from IIM.
- Important symbols: `mx35_read_cpu_rev()`, cached `mx35_cpu_rev`, exported `mx35_revision()`.
- Dependencies/integration/risk: same pattern as other IIM-based revision files; fatal on missing DT mapping.
