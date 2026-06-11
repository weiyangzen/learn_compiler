# Research: sources/bpf-next/arch/arm/mach-imx/suspend-imx53.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/suspend-imx53.S`
- OCRAM-resident i.MX53 suspend routine. It saves selected IOMUXC pad values, sets M4IF `FDVFS` to force DDR self-refresh, rewrites pads into low-power state, executes WFI, then restores pads and clears `FDVFS`.
- Dependencies are exact field offsets of `struct imx5_cpu_suspend_info` from `pm-imx5.c`. Risk: any struct layout drift breaks assembly silently.
