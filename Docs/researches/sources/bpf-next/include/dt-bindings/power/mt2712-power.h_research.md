# Research: sources/bpf-next/include/dt-bindings/power/mt2712-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mt2712-power.h`
Purpose: MT2712 power-domain IDs. Important symbols: MM, VDEC, VENC, ISP, audio, USB/USB2, MFG plus three MFG subclusters. Dependencies: none. Integration: DTS attaches blocks to these SCPSYS domains. Risks/study: GPU split across main and `SC1-3` domains is important for dependency modeling.
