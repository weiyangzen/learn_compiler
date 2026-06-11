# Research: sources/bpf-next/drivers/clk/renesas/rcar-usb2-clock-sel.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-usb2-clock-sel.c`
- Purpose: small built-in Renesas platform driver exposing a single clock gate-like `clk_hw` for R-Car Gen3 USB2 clock selection, while also programming `USB20_CLKSET0` for the special EXTAL-only case.
- Important symbols: `usb2_clock_sel_priv` stores MMIO base, bulk clocks `ehci_ohci`/`hs-usb-if`, shared resets, and detected `usb_extal`/`usb_xtal` presence; `CLKSET0_EXTAL_ONLY` is the key register encoding; `usb2_clock_sel_enable()` deasserts reset, enables both input clocks, then writes selector state.
- Dependencies/config: Linux CCF (`clk_hw`, `clk_bulk_*`), reset framework, runtime PM, OF provider registration, and `compatible = "renesas,rcar-gen3-usb2-clock-sel"`.
- Integration role: acts as a compatibility shim. Comment explicitly says the hardware is mux-like, but the driver presents it as a gate because EHCI/OHCI consumers do not use `clk_set_parent()`.
- Risks: probe/runtime PM paths use `pm_runtime_get_sync()` without checking its return value; suspend/resume also ignore failure. `dev_set_drvdata()` and `platform_set_drvdata()` are redundant. EXTAL/XTAL detection is presence-by-rate only, so odd firmware/clock-provider behavior could misclassify.
- Study notes: the only register touched is `USB20_CLKSET0`; the “EXTAL only” write happens only when `usb_extal` exists and `usb_xtal` does not.
