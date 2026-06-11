# Research: sources/bpf-next/arch/arm/mach-imx/suspend-imx6.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/suspend-imx6.S`
- OCRAM-resident i.MX6 suspend path. It stores physical resume information into SRC GPRs, synchronizes L2, forces MMDC self-refresh, floats DDR IOs, stages RBC timing, enters WFI, then restores IOs and resumes either directly or via the `resume:` path.
- Dependencies: exact offsets of `struct imx6_cpu_pm_info`, MMDC/SRC/GPC/CCM register semantics, and `IMX_DDR_TYPE_LPDDR2` handling. Risks/study notes: this file is ABI-coupled to C metadata and has many timing-sensitive busy loops.
