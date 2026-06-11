# Research: sources/bpf-next/include/dt-bindings/power/rockchip,rk3562-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rockchip,rk3562-power.h`
Purpose: Rockchip RK3562 power-domain IDs. Important symbols: per-CPU domains, `CORE_ALIVE`, `PMU/PMU_ALIVE`, `NPU`, `GPU`, and logic domains `DDR/VEPU/VDPU/VI/VO/RGA/PHP/LOGIC_ALIVE`. Dependencies: none. Integration: DTS uses these indices with the RK3562 power-domain driver. Risks/study: explicit `PMU_ALIVE` and `LOGIC_ALIVE` are distinct from the main PMU/logic domains.
