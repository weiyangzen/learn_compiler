# Research: sources/bpf-next/drivers/phy/freescale/Kconfig

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/freescale/Kconfig`
Purpose: Kconfig menu for multiple NXP/Freescale PHY drivers.

Important symbols/configuration: adds options for i.MX8MQ USB3, Mixel LVDS, Mixel MIPI DPHY, i.MX8M PCIe, i.MX8QM HSIO, Samsung HDMI PHY, and Layerscape Lynx 28G. Most select `GENERIC_PHY`; some also select `REGMAP_MMIO`, `GENERIC_PHY_MIPI_DPHY`, or depend on `COMMON_CLK`.

Dependencies: the first block is gated by `(ARCH_MXC && ARM64) || COMPILE_TEST`; `PHY_FSL_LYNX_28G` sits outside that block and depends on `ARCH_LAYERSCAPE || COMPILE_TEST`. The MIPI DPHY/LVDS entries require OF, and some require `HAS_IOMEM`.

Integration role: controls which objects in the Freescale PHY Makefile are built and reveals subsystem coverage in this directory.

Risks: options are broad but binding/property expectations live in source, not here.

Study notes: for this work item, the relevant symbols are `PHY_MIXEL_MIPI_DPHY` and `PHY_FSL_IMX8M_PCIE`.
