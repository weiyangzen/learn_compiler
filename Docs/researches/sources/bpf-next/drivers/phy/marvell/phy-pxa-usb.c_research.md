# Research: sources/bpf-next/drivers/phy/marvell/phy-pxa-usb.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-usb.c`
- Purpose: older Marvell PXA/MMP UTMI PHY driver with version-specific initialization for MMP2, PXA910, and PXA168.
- Important symbols: `pxa_usb_phy_version` selects special cases; `u2o_*` helpers do posted writes with readback; `pxa_usb_phy_init()` performs UTMI power-up, PLL/TX/RX tuning, VCO/RCAL pulses, optional PXA168 IVREF/OTG tweaks.
- Dependencies/integration: generic PHY `.init/.exit`, DT match data or non-DT lookup fallback (`phy_create_lookup()` for legacy UDC/EHCI/OTG drivers), one MMIO resource.
- Risks: PLL-ready timeout only emits a warning and still returns success; no clock resource is used despite `clk.h` include; lots of magic values are version-gated but otherwise undocumented.
- Study notes: PXA168 has the largest divergence, including a board-specific IVREF override and OTG add-on enable.
