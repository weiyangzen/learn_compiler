# Research: sources/bpf-next/include/linux/soc/ti/omap1-usb.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/omap1-usb.h`
- Purpose: shared legacy OMAP USB/OTG register definitions used across platform, UDC, PHY, and OHCI code.
- Important symbols: base addresses for OMAP1/2 UDC/OTG, many OTG register offsets and bitfields, and OMAP1 transceiver-control register definitions.
- Dependencies/integration: comments acknowledge cross-subsystem coupling; multiple drivers rely on this common raw register vocabulary.
- Risks/study notes: this header hardcodes SoC physical addresses and mixes generations, so call sites must choose the right base/constants carefully.
