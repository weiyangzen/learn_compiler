# Research: sources/bpf-next/include/dt-bindings/power/rk3066-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rk3066-power.h`
Purpose: Rockchip RK3066 power-domain IDs grouped by voltage domain. Important symbols: A9 core domains, debug/SCU, logic domains like video/VIO/GPU/PERI/CPU/ALIVE, and `RTC`. Dependencies: none. Integration: DTS uses these IDs with the Rockchip PMU/power driver. Risks/study: comments encode voltage-domain grouping, which matters when reading driver logic.
