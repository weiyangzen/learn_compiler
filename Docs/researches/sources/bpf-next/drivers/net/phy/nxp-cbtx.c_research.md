# Research: sources/bpf-next/drivers/net/phy/nxp-cbtx.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/nxp-cbtx.c`
- Purpose: Driver for the embedded 100BASE-TX PHY inside the NXP SJA1110 switch.
- Important symbols/config:
  - Registers cover MDIX mode, true powerdown, RX error counter, and IRQ control.
  - `CBTX_MODE_CTRL_STAT_AUTO_MDIX_EN` and `CBTX_MODE_CTRL_STAT_MDIX_MODE` implement the full MDI/MDIX policy.
- Dependencies:
  - Mostly generic phylib (`genphy_soft_reset`, `genphy_config_aneg`, `genphy_read_status`, suspend/resume).
- Integration role:
  - `cbtx_soft_reset()` first clears “true power down”, then delegates to generic reset.
  - `cbtx_config_aneg()` applies MDI/MDIX policy and then runs generic autoneg.
  - `cbtx_get_*` exposes one ethtool stat: `100btx_rx_err`.
- Risks:
  - Status/IRQ handling is simple and relies on hardware-specific IRQ enable-state masking done in software by reading both `CBTX_IRQ_STAT` and `CBTX_IRQ_ENABLE`.
- Study notes:
  - This is a compact example of a vendor PHY driver that adds just enough policy around generic 100BASE-TX behavior.
