# Research: sources/bpf-next/include/dt-bindings/reset/imx8mp-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/imx8mp-reset.h`
Purpose: i.MX8MP top-level reset IDs. Important symbols: A53 core/debug/ETM/L2 resets, M7 reset, USB/PCIe/HDMI/media/GPU/VPU/NOC resets, and `RESET_NUM`. Dependencies: none. Integration: DTS references these IDs for SRC-managed reset lines. Risks/study: several entries are controller enables or turnoff controls rather than pure reset lines, consistent with NXP SRC bindings.
