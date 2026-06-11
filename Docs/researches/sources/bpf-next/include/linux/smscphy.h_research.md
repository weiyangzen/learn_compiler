# Research: sources/bpf-next/include/linux/smscphy.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/smscphy.h`
- Purpose: register definitions and shared helper prototypes for SMSC/Microchip PHY drivers.
- Important symbols: MII register numbers (`MII_LAN83C185_*`), interrupt bits, power/energy state bits, tunable/probe helpers, and LAN874x WoL MMD register/bit definitions.
- Dependencies/integration: consumes `struct phy_device`, `irqreturn_t`, and `struct ethtool_tunable`; this header centralizes common PHYLIB-facing hooks like `smsc_phy_config_intr()`, `lan87xx_read_status()`, and WoL-related constants.
- Risks/study notes: interrupt masks mix literal shifts and `BIT()`, so callers need to keep width/sign expectations straight. `MII_LAN83C185_ISF_INT_ALL` is `0x0e`, which does not mean “all bits” in the obvious sense and deserves checking against driver logic.
