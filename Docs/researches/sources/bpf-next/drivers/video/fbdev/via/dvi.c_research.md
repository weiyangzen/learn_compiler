# Research: sources/bpf-next/drivers/video/fbdev/via/dvi.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/dvi.c`
- Purpose: Detects/configures VIA DVI/TMDS hardware, queries EDID over DDC, chooses DVI timing constraints, and enables/disables DVI output paths.
- Important symbols/configuration: `viafb_tmds_trasmitter_identify()` probes VT1632 or integrated TMDS; `viafb_dvi_sense()` toggles pads/registers and checks hotplug/DDC; `viafb_dvi_query_EDID()` looks for EDID v1 header bytes; `dvi_get_panel_size_from_DDCv1()` parses descriptor blocks for max pixel clock; `viafb_dvi_set_mode()` may swap to reduced blanking when `max_pixel_clock` is exceeded; `viafb_dvi_enable/disable()` programs output routing/skew/power.
- Dependencies: `linux/via_i2c.h`, `linux/via-core.h`, many global VIA state variables (`viaparinfo`, platform/layout flags), and register helpers/macros from the VIA stack.
- Integration role: This is the DVI-specific output module that feeds panel capability data into modesetting and then applies the output-interface-specific register sequence during `viafb_setmode()`.
- Risks: Strong dependence on mutable global singleton state; EDID handling is very shallow and only extracts one descriptor type; `viafb_dvi_query_EDID()` restores the TMDS target address only on the success path shown here, so a failed probe can leave the global target address changed.
- Study notes: Track three stages separately: transmitter identification, DDC/EDID capability probing, and final output enable. The global `tmds_chip_info.output_interface` field is the routing pivot.
