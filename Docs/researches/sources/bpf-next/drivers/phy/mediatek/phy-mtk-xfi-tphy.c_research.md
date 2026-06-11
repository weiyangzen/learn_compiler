# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-xfi-tphy.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-xfi-tphy.c`
Purpose: MediaTek 10G Ethernet SerDes/XFI T-PHY driver for mt7988-class hardware. It configures one PHY for multiple Ethernet interface modes from 1G SGMII/1000Base-X up to USXGMII/10GBase-R.

Important symbols/configuration:
- `struct mtk_xfi_tphy` stores base registers, reset control, two clocks (`"topxtal"`, `"xfipll"`), and a `da_war` flag for a 10GBase-R erratum.
- `mtk_xfi_tphy_setup()` is the core routine: it derives mode classes (`is_1g`, `is_2p5g`, `is_5g`, `is_10g`), selects LynxI vs USXGMII PCS, writes PLL/RXFE/CDR/EQ/PHYA settings, applies erratum tuning, releases resets, selects Gen2 vs Gen3 PCS mode, then enables MAC clock and TX data.
- `mtk_xfi_tphy_set_mode()` accepts only `PHY_MODE_ETHERNET` plus a narrow set of `PHY_INTERFACE_MODE_*` values.
- `mtk_xfi_tphy_reset()` uses an external reset controller rather than internal reset bits.

Dependencies:
- Generic PHY framework, Ethernet PHY interface enums, MMIO resource 0, bulk clocks, reset controller, and optional DT boolean `mediatek,usxgmii-performance-errata`.

Integration role:
- Provides a reusable PHY block to MAC/PCS consumers that need to switch the SerDes between SGMII-family and USXGMII/10G modes.

Risks:
- Large portions of setup are raw magic-value writes; maintainability depends on vendor documentation not present here.
- `set_mode()` immediately performs full hardware programming; callers must already have clocks/reset sequencing aligned with this expectation.
- No readback validation of most programmed values.

Study notes:
- Treat `mtk_xfi_tphy_setup()` as the entire design: it is effectively a handwritten mode table encoded as conditional masked writes.
- The distinction between LynxI PCS for 1G/2.5G and USXGMII PCS for 5G/10G is the main architectural split.
