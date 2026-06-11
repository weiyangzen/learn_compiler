# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/sdi.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/sdi.c`
- Purpose: SDI output driver for OMAP3-style DSS, covering clock calculation, regulator/power sequencing, manager hookup, and optional OF port-based init.
- Important symbols: singleton `sdi`, `sdi_calc_clock_div()`, `sdi_display_enable()/disable()`, `sdi_connect()/disconnect()`, `sdi_init_port()/uninit_port()`.
- Dependencies: DSS clock/divider helpers, SDI-specific low-level functions (`dss_sdi_init/enable/disable`), regulator API, component framework, OF graph.
- Integration role: another DSS output implementation parallel to HDMI/VENC; it exposes `omapdss_sdi_ops` and drives the LCD manager in SDI mode.
- Risks: global singleton and dual init paths (`component` bind vs `init_port`) can be subtle; clock search widens acceptable pixel clock error heuristically; exact reasons for early clock-div write are explicitly unknown in comments.
- Study notes: SDI forces rising-edge data/sync clocking and bypass IO pad mode; `datapairs` can come from runtime ops or OF endpoint property.
