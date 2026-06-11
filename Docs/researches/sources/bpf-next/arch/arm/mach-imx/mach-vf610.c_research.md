# Research: sources/bpf-next/arch/arm/mach-imx/mach-vf610.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-vf610.c`
- Purpose: DT machine descriptor for Vybrid VF5xx/VF6xx with CPU-type detection from MSCM.
- Important symbols: `vf610_detect_cpu()`, `vf610_init_machine()`, compat list for VF500/VF510/VF600/VF610/VF610M4.
- Dependencies/integration/risk: CPU type is inferred from MSCM `CPxCOUNT/CPxCFG1`; this determines later feature gating.
