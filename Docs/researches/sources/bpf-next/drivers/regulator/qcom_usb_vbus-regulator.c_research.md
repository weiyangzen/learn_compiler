# Research: sources/bpf-next/drivers/regulator/qcom_usb_vbus-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/qcom_usb_vbus-regulator.c`
- Purpose: minimal Qualcomm PMIC VBUS output regulator driver. It exposes OTG VBUS enable/disable and current-limit control through the regulator framework.
- Important symbols/config: `CMD_OTG`, `OTG_CURRENT_LIMIT_CFG`, and `OTG_CFG` define the PMIC registers; `curr_table[]` is the fixed current-limit table; `qcom_usb_vbus_rdesc` is the shared descriptor template.
- Integration flow: probe reads the PMIC base address from the node `reg` property, gets the parent regmap, fills descriptor register offsets (`enable_reg`, `csel_reg`), registers the regulator, then clears `OTG_EN_SRC_CFG` to force software control of VBUS enable.
- Dependencies: regulator regmap helpers, DT regulator init data, parent MFD regmap.
- Risks: `qcom_usb_vbus_rdesc` is a mutable global descriptor that probe rewrites per instance, so multiple instances would share and overwrite register offsets. The final `regmap_update_bits()` return value is ignored.
- Study notes: this file is purely a thin register binding; there is no voltage selection logic, only enable state plus indexed current limits.
