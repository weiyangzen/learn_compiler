# Research: sources/bpf-next/include/dt-bindings/power/px30-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/px30-power.h`
Purpose: Rockchip PX30 power-domain IDs grouped by voltage domain. Important symbols: core A35 CPU/SCU, logic domains like USB/DDR/SD/crypto/GMAC/VPU/VO/VI/GPU, and `PX30_PD_PMU`. Dependencies: none. Integration: DTS uses these IDs for the PX30 power-domain controller. Risks/study: comments matter because identical numbering is interpreted in different voltage-domain groupings.
