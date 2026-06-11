# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-ap806.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-ap806.c`
- Purpose: AP806 pinctrl definition for 20 MPP pins with a much smaller mux matrix than older Armada parts.
- Important symbols: `armada_ap806_mpp_modes[]`, single regmap-backed control block `MPP_FUNC_CTRL(0, 19, NULL, mvebu_regmap_mpp_ctrl)`, one GPIO range `0..19`, and `armada_ap806_pinctrl_probe()`.
- Dependencies/config: DT compatible is `marvell,ap806-pinctrl`; probe requires `pdev->dev.parent` because register access goes through the parent syscon/regmap; final registration uses `mvebu_pinctrl_simple_regmap_probe(pdev, pdev->dev.parent, 0)`.
- Integration role: pure descriptor layer for the MVEBU core, using regmap instead of direct MMIO.
- Risks: the function name `"i2c0", "sdk"` for MPP 5 looks inconsistent with the usual `"sck"` spelling used elsewhere; `armada_ap806_pinctrl_info` is a static mutable singleton set up in probe.
- Study notes: this file is the simplest regmap-backed example in the MVEBU family and useful for comparing against MMIO-backed variants.
