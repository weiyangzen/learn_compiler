# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.c`
- Purpose: PHY-specific support layered over the driver’s MIIM access path: ID probing, register read/write wrappers, resets, power management, link-mode initialization, and AR803X-specific tuning.
- Important symbols/configuration: IEEE MII register constants, AR8031 debug register offsets, `PHY_AR803X_ID`, TX clock delay bit `PHY_AR8031_SERDES_TX_CLK_DLY`, and hibernation-disable bit `PHY_AR8031_PS_HIB_EN`.
- Integration role: `pch_gbe_reset()` calls `pch_gbe_phy_get_id()`, `pch_gbe_phy_init_setting()`, and `pch_gbe_phy_set_rgmii()`. Probe and suspend/resume paths call power and reset helpers. Platform data in `struct pch_gbe_privdata` controls whether TX delay and hibernation-disable steps run.
- Risks: unknown PHY IDs cause AR803X-specific tuning helpers to return `-EINVAL`; the driver logs but otherwise depends on platform compatibility. `pch_gbe_phy_sw_reset()` does not poll for reset completion, it only delays `1us`.
- Study notes: the file shows the driver is not phylib-native; it programs PHY state through legacy MII helpers and device-specific MIIM transactions.
