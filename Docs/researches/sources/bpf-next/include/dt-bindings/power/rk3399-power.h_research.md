# Research: sources/bpf-next/include/dt-bindings/power/rk3399-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rk3399-power.h`
Purpose: Rockchip RK3399 power-domain IDs across little core, big core, logic, center, GPU, and PMU domains. Important symbols: cluster-local CPUs/SCUs, many multimedia/peripheral domains, center subdomains like `VCODEC/VDU/RGA/IEP`, and `GPU`. Dependencies: none. Integration: DTS power-domain phandles use these IDs. Risks/study: one of the denser Rockchip maps; several related display and ISP domains are independently switchable.
