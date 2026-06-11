# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_tmds_clk.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_tmds_clk.c`
Purpose: custom clock provider for HDMI TMDS generation, exposing parent selection plus divider/half-clock control through HDMI PLL/PAD registers. Key logic is in `sun4i_tmds_determine_rate()`, `sun4i_tmds_calc_divider()`, `sun4i_tmds_set_rate()`, and `sun4i_tmds_get/set_parent()`.
Dependencies/integration: created during HDMI bind and then used by mode validation, DDC parent clock selection, and enable paths. Risks/study notes: divider search is limited to small integer ranges and prefers rates not above target; register semantics are partly inferred from hardware behavior, so the `div_offset` variant knob is critical to SoC correctness.
