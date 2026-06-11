# Research: sources/bpf-next/include/dt-bindings/power/rk3588-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rk3588-power.h`
Purpose: Rockchip RK3588 power-domain IDs across many voltage domains. Important symbols: little and big CPU cores, NPU top/subdomains, GPU, VCODEC/VENC/VDEC, DDR banks, extensive logic domains, and `PMU1`. Dependencies: none. Integration: DTS uses these IDs with the RK3588 PMU. Risks/study: multi-bank DDR/NPU/video partitioning is much finer than older SoCs; keep domain/controller assumptions explicit.
