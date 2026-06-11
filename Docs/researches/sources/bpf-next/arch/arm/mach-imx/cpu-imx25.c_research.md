# Research: sources/bpf-next/arch/arm/mach-imx/cpu-imx25.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx25.c`
- Purpose: i.MX25 silicon revision detection from IIM.
- Important symbols: `mx25_read_cpu_rev()`, cached `mx25_cpu_rev`, exported `mx25_revision()`.
- Dependencies/integration/risk: depends on DT-compatible `fsl,imx25-iim`; simple rev mapping, but uses `BUG_ON(!iim_base)` so DT mapping failure is fatal.
