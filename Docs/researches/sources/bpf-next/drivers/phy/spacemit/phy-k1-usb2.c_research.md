# Research: sources/bpf-next/drivers/phy/spacemit/phy-k1-usb2.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/spacemit/phy-k1-usb2.c`
- Purpose: SpacemiT K1 USB2 PHY init/teardown and host-disconnect handling over an MMIO regmap.
- Important symbols: `spacemit_usb2phy_init()` enables the clock, programs 24 MHz divider settings, polls `PHY_PLL_RDY`, then enables clocks/resets and HSTXP logic; `.disconnect` writes `PHY_K1_HS_HOST_DISC_CLR`.
- Dependencies/config: one prepared clock, one MMIO resource converted to regmap; generic PHY ops use `.init/.exit/.disconnect`.
- Integration role: low-level bring-up helper for K1 UDC/EHCI/OTG/XHCI according to Kconfig help.
- Risks/study notes: uses `clk_enable/clk_disable` instead of prepare/unprepare in init/exit because the clock was obtained pre-prepared. Failure path after `clk_enable()` oddly calls `clk_disable()` immediately inside the error branch before returning, which is harmless but unusual. No explicit reset controller use is visible.
