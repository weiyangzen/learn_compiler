# Research: sources/bpf-next/drivers/phy/socionext/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/Kconfig`
- Purpose: Kconfig surface for UniPhier PHY drivers: USB2, USB3, PCIe, AHCI.
- Important symbols/config: `PHY_UNIPHIER_USB2`, `PHY_UNIPHIER_USB3`, `PHY_UNIPHIER_PCIE`, `PHY_UNIPHIER_AHCI`; each selects `GENERIC_PHY`, USB2 also selects `MFD_SYSCON`.
- Dependencies: mostly `ARCH_UNIPHIER || COMPILE_TEST`, `OF`, `HAS_IOMEM`; PCIe and AHCI default to their controller configs.
- Integration role: controls which driver objects in the local Makefile are built.
- Risks/study notes: USB3 support is split across HS and SS PHY object files in Makefile, but Kconfig presents them as one option.
