# Research: sources/bpf-next/include/dt-bindings/clock/mt7986-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt7986-clk.h`
Purpose: MT7986 binding header for PLLs, top clockgen, infra, dual SGMII blocks, and Ethernet gates. Important symbols include router-oriented clocks such as `CLK_TOP_NETSYS_*`, `CLK_TOP_U2U3_*`, and Ethernet WOCPU gates.
Dependencies/integration: targeted at the MT7986 networking platform, tying DT to clock providers for flash, PCIe, USB, SGMII, and Ethernet datapaths. Risks/study notes: compared with MT7988, this file is smaller and flatter; per-block counts are not present everywhere, so driver table sizing must come from provider code, not this header.
