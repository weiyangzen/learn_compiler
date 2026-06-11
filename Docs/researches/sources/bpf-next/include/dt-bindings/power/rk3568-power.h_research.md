# Research: sources/bpf-next/include/dt-bindings/power/rk3568-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/rk3568-power.h`
Purpose: Rockchip RK3568 power-domain IDs. Important symbols: per-CPU core domains, `CORE_ALIVE`, `PMU`, `NPU`, `GPU`, and logic/media domains like `VI/VO/RGA/VPU/RKVDEC/RKVENC/PIPE/LOGIC_ALIVE`. Dependencies: none. Integration: DTS attaches devices to these power islands. Risks/study: alive domains are separate from the main functional domains.
