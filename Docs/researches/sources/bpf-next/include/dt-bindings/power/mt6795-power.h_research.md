# Research: sources/bpf-next/include/dt-bindings/power/mt6795-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mt6795-power.h`
Purpose: MT6795 power-domain IDs. Important symbols: MM, VDEC, VENC, ISP, MJC, audio, GPU async/2D/main, modem. Dependencies: none. Integration: DTS uses these indices against MT6795 SCPSYS. Risks/study: legacy domain naming includes `MJC`, which is easy to forget when auditing consumers.
