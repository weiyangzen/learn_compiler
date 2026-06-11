# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-am62.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-am62.c`
- Purpose: TI AM62 glue driver configuring wrapper registers, PHY PLL reference clock programming through syscon, optional VBUS divider, TI erratum workaround, child core population, and wrapper-level PM.
- Important symbols/config: `struct dwc3_am62`, `dwc3_ti_init`, `phy_syscon_pll_refclk`, rate table `dwc3_ti_rate_table`, wrapper registers like `USBSS_MODE_CONTROL`, `USBSS_WAKEUP_CONFIG`, `USBSS_DEBUG_CFG`; DT properties `ti,syscon-phy-pll-refclk`, `ti,vbus-divider`.
- Dependencies: syscon/regmap, clocks, OF child population, PM runtime, wrapper MMIO, optional second resource for PHY erratum fix.
- Integration role: prepares TI-specific hardware environment before spawning the generic DWC3 core as a child platform device via `of_platform_populate`; PM keeps the wrapper and refclk coherent across suspend/resume.
- Risks: clock-rate matching is table-driven and rejects unsupported refclk values; resume path infers power/context loss by reading `USBSS_DEBUG_CFG`; wakeup configuration depends on current operational mode bits in wrapper status rather than direct core state.
- Study notes: this file is mostly pre-core hardware enablement; compare its PM with core PM to see how wrapper-level context loss is handled separately from DWC3 internal reinit.
