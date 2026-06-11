# Research: sources/bpf-next/include/dt-bindings/reset/cix,sky1-s5-system-control.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/cix,sky1-s5-system-control.h`
Purpose: CIX SKY1 S5 system-control reset IDs. Important symbols: PM/sensor resets, large S0-domain groups for DDR/GIC/GPU/NPU/VPU/ISP/DPU/DP/audio/CSI/GMAC/PCIe/USB PHY/controllers, and RCSU reset groups. Dependencies: none. Integration: DTS reset references use these IDs with the SKY1 S5 system-control provider(s). Risks/study: very large flat namespace spanning different logical reset groups; comments are required to understand ownership.
