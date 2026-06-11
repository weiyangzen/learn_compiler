# Research: sources/bpf-next/arch/arm/mach-imx/resume-imx6.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/resume-imx6.S`
- Physical resume trampoline for i.MX6. It invalidates L1, optionally resumes L2C310, then branches into generic `cpu_resume`.
- Integration role: `pm-imx6.c` stores `__pa_symbol(v7_cpu_resume)` in OCRAM metadata so low-level suspend code can resume into this entry point.
