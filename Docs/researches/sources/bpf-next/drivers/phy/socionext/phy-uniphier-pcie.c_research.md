# Research: sources/bpf-next/drivers/phy/socionext/phy-uniphier-pcie.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-pcie.c`
- Purpose: PCIe PHY driver for UniPhier legacy and newer SoCs, including dual-PHY handling and syscon-based mode selection.
- Important symbols: TESTIO helpers (`uniphier_pciephy_testio_*`) read/write internal PHY parameter space; `uniphier_pciephy_set_param()` updates EQ/VCO/PLL fields; `uniphier_pciephy_init()` enables clocks/resets, forces single-port selection, optionally tunes one or two PHYs, then deasserts PHY reset.
- Dependencies/config: legacy path uses `"gio"` and `"link"` clocks/resets; non-legacy uses unnamed clock/reset; optional `"socionext,syscon"` regmap is used by `set_phymode` callbacks for LD20/NX1.
- Integration role: exposes one PHY provider for PCIe consumers and handles board/SoC muxing into PCIe mode.
- Risks/study notes: syscon mode change is best-effort and silently skipped if phandle lookup fails. Parameter tuning is entirely table-free and hard-coded in source, making silicon revisions sensitive to this file.
