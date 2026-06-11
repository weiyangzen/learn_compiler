# Research: sources/bpf-next/include/dt-bindings/clock/cix,sky1.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/cix,sky1.h`
Purpose: very large DT clock ID list for CIX SKY1. Important symbols: CPU/DSU clusters, CSI/DP/DPU/NPU/VPU/ISP, audio, GMAC/USB/PCIe, DDR, sensor hub, FCH peripheral clocks, and PLL outputs. Dependencies/integration: flat ABI for a large multi-domain clock controller; DTS peripherals select clocks by these global IDs. Risks/study notes: extremely broad namespace with no count macro, skipped ID range comment (`267~271`), and many near-duplicate names; careful domain mapping is required.
