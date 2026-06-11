# Research: sources/bpf-next/include/dt-bindings/power/mt8173-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mt8173-power.h`
Purpose: MT8173 power-domain IDs. Important symbols: VDEC, VENC, ISP, MM, `VENC_LT`, audio, USB, MFG async/2D/main. Dependencies: none. Integration: DTS power-domain properties reference these IDs. Risks/study: `VENC_LT` is a dedicated low-tier encoder island and not interchangeable with `VENC`.
