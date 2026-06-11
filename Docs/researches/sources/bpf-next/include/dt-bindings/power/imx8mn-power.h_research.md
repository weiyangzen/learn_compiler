# Research: sources/bpf-next/include/dt-bindings/power/imx8mn-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx8mn-power.h`
Purpose: i.MX8MN power-domain IDs for main and display blocks. Important symbols: `HSIOMIX`, `OTG1`, `GPUMIX`, `DISPMIX`, `MIPI`, plus `IMX8MN_DISPBLK_PD_*`. Dependencies: none. Integration: DTS attaches devices to main or display-subblock domains using these values. Risks/study: display subdomain numbering restarts at zero, so it is a distinct namespace.
