# Research: sources/bpf-next/drivers/net/phy/smsc.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/smsc.c`
Purpose: shared SMSC/Microchip PHY driver code for LAN83C185/LAN8187/LAN8700/LAN8710/LAN874x families, adding interrupt control, EDPD tuning, MDI/MDIX handling, stats, and WoL.
Important symbols/config: `struct smsc_phy_priv` stores EDPD policy and WoL mode; `smsc_phy_probe()` allocates it and reads `smsc,disable-energy-detect`; `lan87xx_read_status()` implements EDPD wake workaround; `lan87xx_config_aneg()` and `lan87xx_phy_config_init()` manage MDIX override; `lan874x_*wol*()` programs pattern/magic/unicast wake filters via PCS MMD registers.
Dependencies/integration: depends on phylib/genphy, ethtool tunables/statistics/WoL APIs, optional 50 MHz refclk from firmware, and `linux/smscphy.h` register definitions.
Risks/study notes: EDPD behavior changes between poll and IRQ modes; WoL support is only on LAN874x-like parts and limited to one pattern filter; some helpers ignore `stat.bits` and expose raw register counters; the driver mixes vendor strap assumptions with runtime overrides to force a known MDIX default.
