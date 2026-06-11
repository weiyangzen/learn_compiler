# Research: sources/bpf-next/drivers/phy/rockchip/Kconfig

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/Kconfig`
- Purpose: build-time menu for Rockchip PHY drivers across display, PCIe, USB, eMMC, MIPI, HDMI/eDP, and combo PHY blocks.
- Important symbols/config: each `config PHY_ROCKCHIP_*` controls one driver object; dependencies encode SoC scope (`ARCH_ROCKCHIP`, `COMPILE_TEST`, `OF`, `COMMON_CLK`, `EXTCON`, `TYPEC`, `HAS_IOMEM`) and select shared subsystems like `GENERIC_PHY`, `USB_COMMON`, `MFD_SYSCON`, or `GENERIC_PHY_MIPI_DPHY`.
- Dependencies/integration: directly drives object inclusion in `drivers/phy/rockchip/Makefile`; the selected symbols show which generic frameworks each driver expects.
- Risks/study notes: a few entries permit `COMPILE_TEST`, but others remain strict to `ARCH_ROCKCHIP`, so coverage differs by driver. Help text also reveals module names for some entries, useful when mapping config to runtime artifacts.
