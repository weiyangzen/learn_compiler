# Research: sources/bpf-next/include/dt-bindings/clock/mt7622-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt7622-clk.h`
Purpose: MT7622 binding header for top clocks, infra, peri, apmixed, audio, SSUSB, PCIe/SATA, Ethernet, and SGMII blocks. Important symbols include interface-related roots (`PCIE*_PIPE_EN`, `SSUSB_*`, `SATA_*`) and many top-level selectors/dividers.
Dependencies/integration: supports router/network SoC clocking across Ethernet, storage, and audio domains. Risks/study notes: `*_PD` in infra/peri sections appears to denote gate/powerdown-style clocks rather than muxes; PCIe, SSUSB, and SGMII each have their own compact provider-local ID spaces.
