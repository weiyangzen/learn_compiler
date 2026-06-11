# Research: sources/bpf-next/drivers/video/fbdev/omap/omapfb.h

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/omapfb.h`
Purpose: central private header for the old OMAP fbdev stack. It defines panel/controller/extif interfaces, device state, memory region structures, notifier plumbing, and several OMAP LCDC-specific signal flags.

Important symbols/configuration: `struct lcd_panel`, `struct lcd_ctrl_extif`, `struct lcd_ctrl`, `struct omapfb_device`, `struct omapfb_plane_struct`, and `struct extif_timings`; flags like `OMAP_LCDC_PANEL_TFT`, `OMAP_LCDC_SIGNAL_MASK`, and event codes `OMAPFB_EVENT_READY`/`DISABLED`.

Dependencies/integration role: shared by all OMAP1-side files in this subset. It is effectively the internal ABI between panel drivers, controller drivers, and the omapfb core.

Risks: broad interface surface with many optional callbacks and mixed responsibilities; some semantics are historical and awkward, e.g. `format_used` workaround and controller methods that are NULL depending on mode.

Study notes: understanding `lcd_panel` vs `lcd_ctrl` vs `lcd_ctrl_extif` is prerequisite for reading the rest of the OMAP1 stack.
