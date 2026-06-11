# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-ss.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-ss.c`
- Purpose: simple Qualcomm SuperSpeed USB PHY driver for 28nm-era hardware using a small MMIO register set, optional split resets, bulk clocks, and bulk regulators.
- Important symbols/config: `qcom_ssphy_do_reset()` supports two hardware models: direct `PHY_RESET` bit toggling when no reset controllers exist, or separate `com` and `phy` reset lines. `PHY_CTRL0/2/4` bits drive PCS clock selection, lane power, ref enable, and test power-down.
- Dependencies/integration: generic PHY, 3 clocks (`ref`, `ahb`, `pipe`), 2 regulators, and optional reset controls.
- Runtime behavior: `power_on()` enables rails/clocks, resets the block, selects PCS clock, powers lane 0, enables ref PHY, and exits test power-down. `power_off()` reverses those register bits then disables clocks/regulators.
- Risks/study notes: there is no status polling or lock/ready verification, so bring-up is optimistic. The driver does not expose or use `mode` after probe, suggesting the stored `enum phy_mode` is leftover scaffolding.
