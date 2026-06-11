# Research: sources/bpf-next/drivers/phy/qualcomm/Kconfig

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/Kconfig`
- Purpose: build-time configuration surface for Qualcomm/Atheros PHY drivers in this subtree.
- Important symbols/configuration: entries include standalone drivers like `PHY_QCOM_EDP`, `PHY_QCOM_QUSB2`, `PHY_QCOM_EUSB2_REPEATER`, `PHY_QCOM_M31_EUSB`, and the `menuconfig PHY_QCOM_QMP` subtree with per-protocol variants. Most entries `select GENERIC_PHY`; some also select `MFD_SYSCON`, `DRM_AUX_BRIDGE`, or `RESET_CONTROLLER`.
- Dependencies/integration: encodes arch/build constraints (`ARCH_QCOM`, `OF`, `COMMON_CLK`, `EXTCON`, `PCI`, `USB`, `NVMEM`) and therefore controls which source files in `qualcomm/Makefile` can participate in a kernel build.
- Risks/study notes: a few options are `bool` rather than `tristate` (`PHY_QCOM_UNIPHY_PCIE_28LP`), and several comments note build restrictions when `EXTCON=m`. The QMP submenu defaults subordinate drivers to `PHY_QCOM_QMP`.
