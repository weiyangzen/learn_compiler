# Research: sources/bpf-next/include/linux/sh_eth.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/sh_eth.h`
- Purpose: platform data for SuperH Ethernet MAC drivers.
- Important symbols: `struct sh_eth_plat_data` with PHY address/IRQ, `phy_interface_t`, MDIO gate callback, MAC address, and link polarity flags.
- Dependencies/configuration: depends on PHY layer and Ethernet address size constants.
- Integration role: platform code provides PHY topology and optional MDIO gating to the MAC driver.
- Risks: platform-data ABI is minimal and board-specific; wrong `phy_interface` or active-low link flags would manifest as broken negotiation or inverted link detection.
- Study notes: this header predates device-tree-centric descriptions and is purely a board wiring contract.
