# Research: sources/bpf-next/include/dt-bindings/power/mediatek,mt6893-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt6893-power.h`
Purpose: MT6893 power-domain IDs. Important symbols: connection, multiple GPU slices, ISP/IPE, VDEC/VENC, display/MDP/audio/ADSP/camera raw domains, and DP TX. Dependencies: none. Integration: DTS expresses fine-grained MediaTek power dependencies with these indices. Risks/study: several functionally related domains are split very granularly, which matters for driver attachment and clock/power ordering.
