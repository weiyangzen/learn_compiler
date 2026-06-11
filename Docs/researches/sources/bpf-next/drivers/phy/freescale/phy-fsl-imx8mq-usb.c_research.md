# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8mq-usb.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8mq-usb.c`
- Purpose: Generic PHY provider for NXP i.MX8MQ/i.MX8MP/i.MX95 USB PHYs. It handles register bring-up, VBUS/clock sequencing, optional PHY tuning from firmware properties, and i.MX95 Type-C analog crossbar (TCA) orientation switching.
- Important symbols/configuration: `struct imx8mq_usb_phy`, `struct tca_blk`, `imx8mq_usb_phy_init()`, `imx8mp_usb_phy_init()`, `imx8mq_phy_power_on/off()`, `imx8m_get_phy_tuning_data()`, `imx8m_phy_tune()`. DT matches select different `phy_ops`; tuning comes from `fsl,phy-*` properties with i.MX95-specific conversion helpers.
- Dependencies/integration: Uses generic PHY, clocks (`phy`, optional `alt`), `vbus` regulator, OF match data, optional second MMIO resource for TCA, and Type-C switch registration via `typec_switch_register()`. Registers as an OF PHY provider with `of_phy_simple_xlate`.
- Risks/study notes: Error paths around optional TCA are asymmetric (`tca_blk_get_typec_switch()` returns `NULL` on switch registration failure, not `ERR_PTR`). Several init/power loops rely on strict register ordering and microsecond delays. The “all defaults” check in `imx8m_phy_tune()` uses bitwise `&` against sentinel `0xffffffff`, which works but is non-obvious.
