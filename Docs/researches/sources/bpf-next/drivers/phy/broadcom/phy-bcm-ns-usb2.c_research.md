# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb2.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-ns-usb2.c`
- Purpose: Northstar USB2 PHY init driver that recalculates PLL NDIV from the actual reference clock and writes it via BCMA/DMU USB2 control.
- Important symbols: `bcm_ns_usb2_phy_init()` enables `ref_clk`, reads `BCMA_DMU_CRU_USB2_CONTROL` fields, derives `usb_pll_ndiv` for a 1.92 GHz target, unlocks DMU PLL settings via syscon magic `0x0000ea68`, writes NDIV, then relocks.
- Dependencies: BCMA register definitions, syscon regmap phandle `"brcm,syscon-clkset"`, `"phy-ref-clk"` clock, generic PHY API.
- Integration role: one-shot initialization provider for USB2 controller consumers.
- Risks: only `.init` is implemented; clock is enabled only temporarily during programming. Reference clock rate of zero is treated as fatal. Magic unlock value is undocumented in-file.
- Study notes: this is more clock-programming glue than a runtime PHY controller.
