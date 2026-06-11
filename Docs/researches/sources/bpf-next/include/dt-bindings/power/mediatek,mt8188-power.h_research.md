# Research: sources/bpf-next/include/dt-bindings/power/mediatek,mt8188-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8188-power.h`
Purpose: MT8188 power-domain IDs. Important symbols: GPU cluster slices, PCIe MAC/PHY, CSIRX, Ethernet, HDMI/DP/eDP, ADSP triplet, audio, VPP/VDO, WPE/VDEC/VENC, image and camera domains. Dependencies: none. Integration: DTS uses these IDs for SCPSYS. Risks/study: names encode subsystem topology; don’t assume contiguous blocks imply shared runtime ownership.
