# Research: sources/bpf-next/include/dt-bindings/power/imx8mm-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx8mm-power.h`
Purpose: i.MX8MM top-level and sub-block power-domain IDs. Important symbols: top-level `IMX8MM_POWER_DOMAIN_*`, plus `IMX8MM_VPUBLK_PD_*` and `IMX8MM_DISPBLK_PD_*`. Dependencies: none. Integration: DTS can target either the main GPC-style domains or child-domain controllers for VPU and display. Risks/study: multiple ID spaces coexist in one header; keep the controller context straight when reading DTS.
