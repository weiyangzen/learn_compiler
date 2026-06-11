# Research: sources/bpf-next/drivers/gpu/drm/bridge/ite-it6263.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ite-it6263.c`
Driver for the ITE IT6263 LVDS-to-HDMI bridge chip. It controls two I2C-accessed register spaces through regmap: the HDMI transmitter and an internal LVDS receiver block whose address is first exposed/configured through the HDMI side. The bridge offers HDMI detect/EDID/infoframe hooks and accepts LVDS input in JEIDA or SPWG mappings.

Important symbols and configuration: `struct it6263` stores the HDMI and LVDS regmaps/clients, downstream bridge, and LVDS topology flags (`lvds_data_mapping`, `lvds_dual_link`, `lvds_link12_swap`). Regmap configs model the HDMI banked register layout and a smaller LVDS register file. `it6263_parse_dt()` reads LVDS data mapping, resolves downstream bridge at port 2, and infers dual-link plus link swap from ports 0/1 using `drm_of_lvds_get_dual_link_pixel_order_sink()`. LVDS setup is split across `it6263_lvds_set_interface()`, `it6263_lvds_set_afe()`, `it6263_lvds_sys_cfg()`, and `it6263_lvds_reset()`. HDMI enable programs HDMI mode, infoframes, AFE behavior based on `HIGH_PIXEL_CLOCK_KHZ`, retries LVDS reconfiguration until `TXVIDSTABLE`, then releases AFE reset and enables packet transmission.

Dependencies and integration: uses regulators, optional reset GPIO, regmap with banked addressing, custom EDID reads over the HDMI DDC engine, HDMI connector helpers, and a next bridge downstream. Mode validation uses `drm_hdmi_compute_mode_clock()` and then defers to the bridge’s own `hdmi_tmds_char_rate_valid()` implementation, which caps pixel clock at 150 MHz and TMDS char rate at 225 MHz.

Risks and study notes: infoframe write helpers ignore `len` beyond blindly bulk-writing expected regions, so callers must provide standard-sized frames. EDID reads poll DDC status and treat `DDC_NOACK/WAITBUS/ARBILOSE` as generic I/O failure. Input bus-format negotiation does not inspect the requested output format; it always returns the DT-declared LVDS mapping if valid, which is correct for this chip model but worth remembering during pipeline tracing.
