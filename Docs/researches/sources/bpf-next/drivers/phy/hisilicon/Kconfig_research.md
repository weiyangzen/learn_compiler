# Research: sources/bpf-next/drivers/phy/hisilicon/Kconfig

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/Kconfig`
- Purpose: Build-time menu for HiSilicon PHY drivers across USB, PCIe, SATA, COMBPHY, and INNO USB2 blocks.
- Important symbols/configuration: `PHY_HI6220_USB`, `PHY_HI3660_USB`, `PHY_HI3670_USB`, `PHY_HI3670_PCIE`, `PHY_HISTB_COMBPHY`, `PHY_HISI_INNO_USB2`, `PHY_HIX5HD2_SATA`. Most select `GENERIC_PHY`; several also select `MFD_SYSCON`.
- Dependencies/integration: Encodes architecture gates (`ARCH_HISI`, `ARCH_HIX5HD2`, `ARM64`), `COMPILE_TEST`, and minimal HW prerequisites like `HAS_IOMEM` or `OF`.
- Risks/study notes: The Kconfig shows which drivers are syscon-backed and which are memory-mapped only. `PHY_HISI_INNO_USB2` is broader (`ARCH_HISI || COMPILE_TEST`) than some other entries, reflecting reuse across more SoCs.
