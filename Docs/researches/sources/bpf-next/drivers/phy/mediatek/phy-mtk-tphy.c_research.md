# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-tphy.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-tphy.c`
Purpose: generic MediaTek “T-PHY” driver covering USB2, USB3, PCIe, SATA, and SGMII variants across three IP versions. It binds child PHY nodes, maps per-port banks, applies SoC/version-specific tuning, and exposes the Linux generic PHY lifecycle (`init`, `power_on`, `power_off`, `exit`, `set_mode`).

Important symbols/configuration:
- `struct mtk_phy_pdata` drives SoC quirks: `avoid_rx_sen_degradation`, `sw_pll_48m_to_26m`, `sw_efuse_supported`, slew-rate defaults, and `version`.
- `struct mtk_phy_instance` is the per-port state: bank pointers, clocks, PHY type, type-switch syscon, eFuse values, USB2 eye parameters, BC1.2 flag, and force-mode flag.
- `mtk_phy_xlate()` is the key integration point: resolves a child PHY, records requested `PHY_TYPE_*`, initializes bank layout (`phy_v1_banks_init`/`phy_v2_banks_init`), reads eFuse and DT properties, applies optional type-switching, and initializes debugfs.
- USB2 tuning centers on `hs_slew_rate_calibrate()`, `u2_phy_props_set()`, OTG mode helpers, and optional 48 MHz to 26 MHz PLL workaround for MT8195.
- USB3/PCIe/SATA use dedicated init paths: `u3_phy_instance_init()`, `pcie_phy_instance_init()`, `sata_phy_instance_init()`.

Dependencies:
- Generic PHY framework, DT child nodes with one-cell PHY specifiers, clocks (`ref`, `da_ref`), optional syscon/regmap for muxing, optional `nvmem-cells` for software eFuse override, and `phy-mtk-io.h` helpers for masked MMIO updates.
- Debugfs support is conditional on `CONFIG_DEBUG_FS`.

Integration role:
- This is the main multi-protocol MediaTek PHY provider. Consumers select a child node plus a `PHY_TYPE_*` arg; the driver then configures the same physical block for USB3/PCIe/SGMII/SATA as needed.

Risks:
- Heavy reliance on register “magic” values and timing delays; correctness is SoC-specific.
- `readl_poll_timeout()` result in slew calibration is intentionally ignored, so failed FM detection silently falls back to a default.
- DT numeric properties are accepted without visible range checking against field widths.
- Type-switch programming via syscon is write-only here; conflicts with other mux owners would be hard to diagnose.

Study notes:
- Best path to understand behavior is `probe -> xlate -> init/power_on`.
- Separate the code mentally by protocol: USB2 is the most featureful path; PCIe/SATA are mostly register recipes layered on the shared U3 banks.
