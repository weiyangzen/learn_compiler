# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge_regs.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge_regs.h`
- Purpose: register offsets and bitfield macros for Verisilicon bridge/panel/DP/DPI control.
- Important symbols: `VSDC_DISP_PANEL_CONFIG*`, `VSDC_DISP_DPI_CONFIG*`, `VSDC_DISP_DP_CONFIG*`, `VSDC_DISP_PANEL_START*`, and `VSDC_DISP_PANEL_CONFIG_EX_COMMIT`.
- Integration role: used by `vs_bridge.c` to translate DRM bus format/polarity state into hardware writes.
- Risks/study notes: macros encode raw shifts with little type safety; review `*_FMT_MASK` vs `*_FMT()` pairings when adding formats.
