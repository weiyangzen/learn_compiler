# Research: sources/bpf-next/drivers/ata/ahci_imx.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_imx.c`
- Purpose: Freescale/NXP i.MX AHCI glue driver covering multiple SoC generations, including PHY CR-bus access, custom SATA power/clock/reset sequencing, i.MX53 temperature monitoring, and i.MX8QM multi-PHY bring-up.
- Important symbols/config: `enum ahci_imx_type` selects behavior. `struct imx_ahci_priv` stores clocks, regmap, PHY handles, hotplug/no-device state, and parsed PHY tuning. `ahci_imx_hotplug` module parameter changes the no-device power-down policy.
- Dependencies/integration: depends on syscon/regmap for `IOMUXC_GPR*`, generic `ahci_platform_*`, generic PHY API, hwmon/thermal for i.MX53, and DT/`device_get_match_data()` for SoC selection. Uses custom port ops with overridden `error_handler` and `softreset`.
- Risks/quirks: `ahci_imx_error_handler()` permanently powers down the link on first no-device detection unless hotplug is enabled, which is a significant behavioral change. PHY programming paths differ sharply across IMX53/6Q/6QP/8QM. DT PHY tuning properties are translated through lookup tables and invalid values silently fall back to defaults with logging.
- Study notes: read the file in layers: low-level PHY CR access helpers, temperature-monitor path, power/enable path (`imx_sata_enable()` / `imx_sata_disable()`), then probe. This is one of the most feature-dense glue drivers in the set.
