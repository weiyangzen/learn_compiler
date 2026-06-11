# Research: sources/bpf-next/drivers/phy/spacemit/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/spacemit/Kconfig`
- Purpose: Kconfig for SpacemiT K1 PCIe/combo PHY and USB2 PHY drivers.
- Important symbols/config: `PHY_SPACEMIT_K1_PCIE`, `PHY_SPACEMIT_K1_USB2`.
- Dependencies: PCIe depends on `COMMON_CLK`, `HAS_IOMEM`, `OF`; USB2 depends on `COMMON_CLK`, `USB_COMMON`, `(ARCH_SPACEMIT || COMPILE_TEST) && OF`.
- Integration role: enables the two SpacemiT driver objects in the Makefile.
- Risks/study notes: PCIe defaults on for `ARCH_SPACEMIT`, USB2 does not.
