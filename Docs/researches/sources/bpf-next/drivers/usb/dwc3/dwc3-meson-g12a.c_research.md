# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-meson-g12a.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-meson-g12a.c`
- Purpose: Amlogic multi-SoC glue for USB2/USB3 PHY control, glue register programming, OTG ID-based role switching, regulator handling, and PM for GXL/GXM/AXG/G12A/A1 families.
- Key symbols/config: `struct dwc3_meson_g12a` and per-SoC `drvdata`; regmaps for `USB_R*` and per-port `U2P_R*`; clock tables and PHY name tables; OTG path uses `usb_role_switch`, `USB_R5_ID_DIG_*`, and optional `vbus` regulator.
- Dependencies/integration: uses `regmap`, `reset_control`, `phy_init/power_on`, `usb_get_dr_mode`, `of_platform_populate`, and discovers both `snps,dwc3` and `snps,dwc2` children to wire a role switch.
- Risks/study notes: several SoC quirks are encoded in data tables, including known broken manual OTG on GXL/GXM; GXL/GXM `num_clks = ARRAY_SIZE(meson_g12a_clocks)` looks intentional but non-obvious; suspend/resume redoes reset and PHY bring-up, so failures can leave partially reinitialized hardware.
