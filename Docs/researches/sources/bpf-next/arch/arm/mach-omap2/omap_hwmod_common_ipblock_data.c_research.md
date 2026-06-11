# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_ipblock_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_ipblock_data.c`
Purpose: provides concrete common hwmod class definitions for shared IP blocks, here only DSS and RFBI. Important symbols are `omap2_dss_hwmod_class` with reset hook `omap_dss_reset`, and `omap2_rfbi_hwmod_class`, both backed by `omap_hwmod_class_sysconfig` structures using `omap_hwmod_sysc_type1`. Dependencies are the hwmod framework and declarations from `omap_hwmod_common_data.h`; integration role is to let SoC hwmod tables point at shared class metadata instead of redefining it. Risk/study note: coverage is narrow in this excerpt, so when studying display bring-up, treat this as the class-level behavior layer, not the full topology.
