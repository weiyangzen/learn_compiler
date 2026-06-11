# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rv1103b-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rv1103b-cru.h`
RV1103B clock binding for a compact SoC with NPU, VEPU, VI/ISP, PMU, HPMCU, and LPMCU domains. The structure is source/root heavy (`*_SRC`, `*_ROOT`, `OUT2IO`) and mixes always-on/PMU/peripheral/media clocks in one namespace; study by power domain, because the names encode that separation more than the numbering does.
