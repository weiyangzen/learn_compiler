# Research: sources/bpf-next/include/dt-bindings/power/rk3368-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rk3368-power.h`
Purpose: Rockchip RK3368 power-domain IDs for little/big CPU clusters and logic domains. Important symbols: `A53_L*`, `SCU_L`, `A53_B*`, `SCU_B`, logic domains, and two GPU slices. Dependencies: none. Integration: DTS uses these to express cluster-specific power relationships. Risks/study: big.LITTLE split is encoded explicitly, so domain names are topology-significant.
