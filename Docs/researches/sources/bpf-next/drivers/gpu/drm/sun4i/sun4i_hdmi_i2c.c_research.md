# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_i2c.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_i2c.c`
Purpose: implements the HDMI block’s DDC engine as a Linux `i2c_adapter`, including FIFO chunking, implicit read/write commands, controller reset, and clocked polling through regmap fields. Important symbols are `fifo_transfer()`, `xfer_msg()`, `sun4i_hdmi_i2c_xfer()`, and `sun4i_hdmi_init_regmap_fields()`, which materialize the per-variant register layout into runtime `regmap_field`s.
Dependencies/integration: depends on `sun4i_hdmi_variant` field descriptors and `sun4i_ddc_create()`/`ddc_clk`; used by the encoder file for EDID reads. Risks/study notes: transfer timing is fully poll-based with fixed 100 kHz assumptions, visible variant initializers in the prompt do not populate `field_ddc_int_mask`, and error handling collapses multiple hardware fault causes to `-EIO`.
