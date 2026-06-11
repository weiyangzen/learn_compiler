# Research: sources/bpf-next/drivers/phy/marvell/phy-armada38x-comphy.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-armada38x-comphy.c`
- Purpose: Armada 38x common PHY driver for Ethernet SerDes lanes, focused on switching GBE-capable lanes between SGMII/1000BASE-X and 2500BASE-X-like speeds by reprogramming generation values.
- Important symbols/configuration: `struct a38x_comphy`, `struct a38x_comphy_lane`, `gbe_mux[][]`, `a38x_comphy_set_mode()`, `a38x_comphy_xlate()`, `a38x_comphy_poll()`. `COMPHY_SELECTOR` must already map the lane to the requested GBE port.
- Dependencies/integration: Direct MMIO, optional `conf` region to gate per-port configuration bits, OF child PHY nodes with `reg`, and phandle args identifying the GBE port.
- Risks/study notes: The driver only supports Ethernet mode changes and assumes firmware/boot setup already muxed the lane for GBE. Xlate rejects incompatible lane/port mappings based on `COMPHY_SELECTOR`, so topology issues surface early.
