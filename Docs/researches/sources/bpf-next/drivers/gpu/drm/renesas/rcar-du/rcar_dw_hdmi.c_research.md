# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_dw_hdmi.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_dw_hdmi.c`
- Purpose: thin platform wrapper for Synopsys DesignWare HDMI on R-Car Gen3, mainly supplying PHY tuning and a mode clock cap.
- Important symbols: `struct rcar_hdmi_phy_params` lookup table, `rcar_hdmi_mode_valid()` limiting pixel clock to 297 MHz, and `rcar_hdmi_phy_configure()` programming three PHY I2C registers.
- Dependencies/configuration: depends on the DW HDMI bridge core (`dw_hdmi_probe/remove`, `dw_hdmi_phy_i2c_write`) and DT compatible `renesas,rcar-gen3-hdmi`.
- Integration role: contributes SoC-specific PHY parameters to a generic DW HDMI driver instead of implementing a full custom encoder.
- Risks: PHY programming is purely table-driven with cutoff comparison; unsupported clocks return `-EINVAL`, and the 297 MHz cap is hardcoded from the table range.
- Study notes: most HDMI behavior is delegated to `dw_hdmi`; this file is mainly a glue layer.
