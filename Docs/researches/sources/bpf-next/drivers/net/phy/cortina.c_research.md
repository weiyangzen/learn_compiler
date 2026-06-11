# Research: sources/bpf-next/drivers/net/phy/cortina.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/cortina.c`
- Purpose: tiny Clause 45 driver for the Cortina CS4340 10G EDC/CDR PHY.
- Important symbols/config: `cortina_probe()` reads chip ID LSB/MSB through device 0 registers and verifies it matches the bound driver. `cortina_read_status()` treats GPIO interrupt-status bit `0x8` as link-up and hardcodes 10G full duplex.
- Dependencies: Clause 45 MDIO access through `mdiobus_c45_read()`, generic `gen10g_config_aneg`.
- Integration role: essentially a binding guard plus a non-generic link-status implementation for a narrow PHY type.
- Risks: status inference is extremely device-specific and only considers one GPIO interrupt bit. No interrupt, power, or advanced mode handling is present.
- Study notes: the driver trusts DT/MDIO discovery enough to bind first, then double-checks chip ID manually before proceeding.
